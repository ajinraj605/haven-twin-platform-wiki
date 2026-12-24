# Database Design

This page explains how the database is used. Tables, items and fields are defined in [Database Schema](Database-Schema).

## 1. The Basics

- The database is **Amazon DynamoDB**.
- **The database holds business records:** devices, owners, activations, schedules, commands and audit history.
- **The [Device Shadow](../03-IoT-Core/IoT-Device-Shadow.md) holds device settings and state:** operating mode, inching time, relay state and firmware version. These are not copied into the database.
- A device is identified by its `serialNumber`, which is also the API `deviceId`. `macAddress` is unique but is not the identity. The AWS Thing name is `HT_<MODEL>_<SERIAL>` and stays the same when ownership changes. If the radio/PCB is replaced, keep the serial, move the MAC mapping in one transaction and write an audit record.
- Users sign in through Cognito. There is no user table. The user ID (`cognitoSub`, stored as `ownerSub`) comes only from an access token the backend has validated.
- V1 allows one active owner per device.
- The AWS Thing and certificate details stored here are a copy; verify them against AWS IoT.

## 2. Device Lifecycle

```text
AVAILABLE → ACTIVATING → CLAIMED → RELEASE_PENDING → REGISTERED → ACTIVATING → CLAIMED
(new)       (being set up) (owned)   (being removed)    (no owner)     (new owner)
```

A device can also be `REVOKED` (compromised) or `RETIRED`.

## 3. How the App Reads and Writes

| Action | What happens |
|---|---|
| Show the home screen | Query the user's devices on `GSI1`, then read each device's Shadow in parallel. If one Shadow read fails, still list that device |
| Open a device | Read `META` and the Shadow |
| Any device request | Read `META` and check `ownerSub` is this user and the status is `CLAIMED`. Use a strongly consistent read for security-sensitive actions |
| Change a setting | Update Shadow `desired`. It is synchronized when the device's `reported` value matches |
| Edit a schedule | Check the Shadow is not in `INCHING` mode, update `SCHEDULES`, then update the Shadow |
| Send a command | Save the `CMD#` item, then publish. The device rejects a command that does not suit its mode |
| Connect or disconnect | An IoT Rule calls a Lambda, which updates `connectionStatus` and `lastSeenAt` |

Other lookups:

- **By MAC:** read the `MAC#` item, then the device.
- **Before provisioning:** read the activation session and factory record together, with `ConsistentRead`.
- **History:** query `OWN#` items for ownership, or the audit table for events.
- **Fleet reports:** export to S3 and query with Athena. Do not scan the table.

## 4. Indexes

There is one index, `GSI1`. Only items that need it carry its keys.

| Used for | Keys | Copied fields |
|---|---|---|
| A user's devices | `U#<sub>`, `D#<serial>` | `thingName`, `friendlyName`, `locationName`, `hardwareModel`, `connectionStatus`, `lastSeenAt` |
| Open activation sessions | `OPEN#ACT`, `<reservationExpiresAt>` | None |

## 5. Write Rules

DynamoDB does not enforce uniqueness or relationships, so every rule below is a **conditional write**. Steps that change several items use one transaction.

### Factory registration

Create the `META`, `FACTORY` and `MAC#` items together. Fail if any already exists.

### Activation

1. **Reserve the device.** Allowed only if no reservation is open and the device is `AVAILABLE`, `REGISTERED` without an owner, or `RELEASE_PENDING`. Save the old status and set `ACTIVATING`.
2. **Verify the device.** A challenge can be used only once and only before it expires.
3. **Commit ownership.** Set the owner and `CLAIMED`, create the `OWN#` item, complete the session and clear the reservation. An existing owner can be replaced only if they had already requested release.
4. **On failure or expiry.** Reconcile AWS resources, then restore the old status (or `REGISTERED` if the Thing and certificate were kept) and clear the reservation. A scheduled Lambda finds expired sessions.

### Release

1. **Owner requests it.** Set `RELEASE_PENDING` and remove the device from the user's list. Their commands stop working immediately.
2. **Device confirms cleanup.** Remove the owner and names, delete schedules, close the `OWN#` item, set `REGISTERED` and reset the Shadow's customer settings. The `releaseId` must match. If a new setup has already reserved the device, keep `ACTIVATING` and save `REGISTERED` as the old status.
3. **If the device was offline.** The new owner can still set it up. It clears the old data first, and the commit in Activation step 3 also does the cleanup in step 2.

### Schedules and commands

- A schedule edit must match the expected `scheduleVersion`. Limit the number per device (for example 20).
- Changing to `INCHING` disables schedules but keeps them.
- The app sends the same `commandId` on retries. If it already exists, return its status and do not publish again, so the relay is not pulsed twice.
- An unfinished command is reported as `TIMED_OUT` after the timeout.

### Events

Late or repeated events must change nothing. Apply a lifecycle change only from the expected previous status, and a presence update only if it is newer than `lastSeenAt`.

## 6. Cost and Operations

- A relay state change writes nothing to the database.
- The home screen costs one query plus one Shadow read per device. If this becomes slow or expensive, consider copying selected Shadow values into `META`.
- Keep `META` under 1 KB, because writes are billed per 1 KB.
- Keep Shadow documents under the AWS limit of 8 KB, and report only changed values.
- Start with on-demand capacity. Enable point-in-time recovery, deletion protection and encryption at rest.
- Expire commands, sessions and audit records with `ttl`. Use the Standard-IA table class for the audit table.

## 7. Never Store

Passwords, refresh tokens, AWS credentials, private keys, temporary provisioning claim keys, Wi-Fi passwords, activation grants or plaintext challenge nonces.

## 8. Open Item

The [MQTT configuration message](../03-IoT-Core/IoT-MQTT-Contract.md) cannot yet carry one-time schedules or start and end dates. Extend it, or leave these out of V1.
