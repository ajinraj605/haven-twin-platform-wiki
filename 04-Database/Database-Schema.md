# Database Schema

**Status:** Proposed schema for the V1 application database.

This page holds the schema diagram and the definition of every field. How the database is used, its indexes, write rules and cost notes are in [Database Design](Database-Design).

The database is Amazon DynamoDB with two tables:

- **`HavenTwin`**: devices, MAC locks, ownership history, activation sessions, schedules and commands.
- **`HavenTwinAudit`**: the audit trail.

Device settings and reported state are not in these tables. They live in the [AWS IoT Device Shadow](../03-IoT-Core/IoT-Device-Shadow.md).

## 1. Schema Overview

```mermaid
erDiagram
    DEVICE_META {
        string partitionKey PK "D#serialNumber"
        string sortKey "META"
        string serialNumber
        string thingName
        string hardwareModel
        string lifecycleStatus
        string activeActivationId
        string previousLifecycleStatus
        string ownerSub
        string ownerActivationId
        string friendlyName
        string locationName
        string certificateId
        string certificateStatus
        string connectionStatus
        string lastSeenAt
        string GSI1PK "U#ownerSub, sparse"
        string GSI1SK "D#serialNumber"
        string createdAt
        string updatedAt
    }

    DEVICE_FACTORY {
        string partitionKey PK "D#serialNumber"
        string sortKey "FACTORY"
        string macAddress
        string hardwareRevision
        string manufacturingBatch
        string firmwareBuildHash
        string factoryFirmwareVersion
        string localTlsCertFingerprint
        string deviceAttestationPublicKey
        string deviceAttestationKeyFingerprint
        string factoryTestStatus
        string manufacturedAt
    }

    MAC_LOCK {
        string partitionKey PK "MAC#macAddress"
        string sortKey "MAC"
        string macAddress
        string serialNumber
        string createdAt
    }

    OWNERSHIP {
        string partitionKey PK "D#serialNumber"
        string sortKey "OWN#activationId"
        string ownerSub
        string activationId
        string ownershipStatus
        string claimedAt
        string releasedAt
        string releaseId
        string releaseReason
        string cleanupStatus
    }

    ACTIVATION {
        string partitionKey PK "ACT#activationId"
        string sortKey "SESSION"
        string activationId
        string sessionType
        string ownerSub
        string serialNumber
        string observedMacAddress
        string observedTlsFingerprint
        string observedKeyFingerprint
        string activationStatus
        string deviceAuthStatus
        string challengeHash
        number challengeExpiresAt
        number challengeConsumedAt
        string verifiedKeyFingerprint
        string deviceProofVerifiedAt
        string grantId
        string thingRegistrationStatus
        string certificateId
        string failureReason
        string reservationExpiresAt
        string GSI1PK "OPEN#ACT, sparse"
        string GSI1SK "reservationExpiresAt"
        number ttl
        string createdAt
        string completedAt
    }

    SCHEDULES {
        string partitionKey PK "D#serialNumber"
        string sortKey "SCHEDULES"
        number scheduleVersion
        string timeZone
        map schedules "keyed by scheduleId"
        string updatedAt
    }

    COMMAND {
        string partitionKey PK "D#serialNumber"
        string sortKey "CMD#commandId"
        string commandId
        string ownerSub
        string commandType
        string requestedState
        number durationMs
        string commandStatus
        string failureReason
        string issuedAt
        string acknowledgedAt
        string completedAt
        number ttl
    }

    AUDIT {
        string partitionKey PK "D#serialNumber"
        string sortKey "timestamp#eventId"
        string eventType
        string result
        string actorType
        string actorId
        string activationId
        string ownerSub
        string previousState
        string newState
        string details
        number ttl
    }

    DEVICE_META ||--|| DEVICE_FACTORY : "same partition"
    DEVICE_META ||--|| MAC_LOCK : "unique MAC"
    DEVICE_META ||--o{ OWNERSHIP : "history"
    DEVICE_META ||--o| SCHEDULES : "owner scoped"
    DEVICE_META ||--o{ COMMAND : "receives"
    DEVICE_META ||--o{ AUDIT : "audit table"
    ACTIVATION }o--o| DEVICE_META : "reserves"
    ACTIVATION ||--o| OWNERSHIP : "creates"
```

## 2. Detailed Table Schemas

Timestamps are ISO-8601 UTC strings unless stated otherwise.

<details>
<summary><strong>1. DEVICE_META</strong> - Current state of one device</summary>

One item per physical device, read on every device request. Table `HavenTwin`.

| Field | Type | Required | Description |
|---|---|---|---|
| `PK` | string | Yes | `D#<serialNumber>`. |
| `SK` | string | Yes | Always `META`. |
| `serialNumber` | string | Yes | Permanent 16-character Crockford Base32 product key, assigned at manufacturing. Also the API `deviceId`. |
| `thingName` | string | Conditional | AWS IoT Thing name, `HT_<MODEL>_<SERIAL>`. Present once the Thing is registered. |
| `hardwareModel` | string | Yes | Uppercase model code, such as `RE5V1C`. |
| `lifecycleStatus` | string | Yes | `AVAILABLE`, `ACTIVATING`, `REGISTERED`, `CLAIMED`, `RELEASE_PENDING`, `REVOKED` or `RETIRED`. |
| `activeActivationId` | string | Conditional | The one open activation or recommission reservation. Removed when it completes, fails or expires. |
| `previousLifecycleStatus` | string | Conditional | Status before the reservation. Present while a reservation is open and restored if it fails. |
| `ownerSub` | string | Conditional | Cognito `sub` of the current owner. Absent when the device is unowned. |
| `ownerActivationId` | string | Conditional | Identifies the `OWNERSHIP` item of the current owner. Present with `ownerSub`. |
| `friendlyName` | string | No | Owner's name for the device. Removed on release. |
| `locationName` | string | No | Owner's room or site label. Removed on release. |
| `certificateId` | string | Conditional | ID of the current operational AWS IoT certificate. The ARN is rebuilt from it. Present after registration. |
| `certificateStatus` | string | Conditional | AWS IoT status of that certificate. Present with `certificateId`. |
| `connectionStatus` | string | No | `ONLINE` or `OFFLINE`, written only from IoT connect and disconnect events. |
| `lastSeenAt` | string | No | Time of the latest connect or disconnect event. |
| `GSI1PK` | string | Conditional | `U#<ownerSub>`. Present only while the owner has access. |
| `GSI1SK` | string | Conditional | `D#<serialNumber>`. Present with `GSI1PK`. |
| `createdAt` | string | Yes | When the item was created. |
| `updatedAt` | string | Yes | When the item was last changed. |

</details>

<details>
<summary><strong>2. DEVICE_FACTORY</strong> - Factory facts and public verification material</summary>

Written once at manufacturing, in the same partition as `DEVICE_META`. Table `HavenTwin`. No private keys are stored.

| Field | Type | Required | Description |
|---|---|---|---|
| `PK` | string | Yes | `D#<serialNumber>`. |
| `SK` | string | Yes | Always `FACTORY`. |
| `macAddress` | string | Yes | Wi-Fi station MAC. A secondary hardware attribute, not an authentication secret. |
| `hardwareRevision` | string | No | PCB revision, recorded when available. |
| `manufacturingBatch` | string | Yes | Factory lot or batch. |
| `firmwareBuildHash` | string | No | Hash of the exact firmware image flashed. Recommended. |
| `factoryFirmwareVersion` | string | Yes | Firmware version flashed at the factory. The current version is in the Shadow. |
| `localTlsCertFingerprint` | string | Yes | Fingerprint of the device's local HTTPS server certificate. |
| `deviceAttestationPublicKey` | string | Yes | Public key used to verify the device's challenge signature. |
| `deviceAttestationKeyFingerprint` | string | Yes | Fingerprint of that public key. |
| `factoryTestStatus` | string | Yes | `PASSED` or `FAILED`. |
| `manufacturedAt` | string | Yes | Factory acceptance time. |

</details>

<details>
<summary><strong>3. MAC_LOCK</strong> - Unique MAC-to-serial mapping</summary>

One item per MAC address. It makes a duplicate factory assignment fail and lets a device be found by MAC. Table `HavenTwin`.

| Field | Type | Required | Description |
|---|---|---|---|
| `PK` | string | Yes | `MAC#<macAddress>`. |
| `SK` | string | Yes | Always `MAC`. |
| `macAddress` | string | Yes | Wi-Fi station MAC. |
| `serialNumber` | string | Yes | Device that holds this MAC. |
| `createdAt` | string | Yes | When the mapping was created. |

</details>

<details>
<summary><strong>4. OWNERSHIP</strong> - Ownership history</summary>

One item for each ownership period of a device. Table `HavenTwin`.

| Field | Type | Required | Description |
|---|---|---|---|
| `PK` | string | Yes | `D#<serialNumber>`. |
| `SK` | string | Yes | `OWN#<activationId>`. |
| `ownerSub` | string | Yes | Cognito `sub` of the owner. |
| `activationId` | string | Yes | Activation that created this ownership. |
| `ownershipStatus` | string | Yes | `CLAIMED`, `RELEASE_PENDING` or `RELEASED`. |
| `claimedAt` | string | Yes | When ownership was committed. |
| `releasedAt` | string | Conditional | When the release completed. |
| `releaseId` | string | Conditional | ID of the release workflow. Present once release is requested. |
| `releaseReason` | string | Conditional | Resale, relocation, owner removal or support recovery. Present once release is requested. |
| `cleanupStatus` | string | Conditional | `PENDING` or `CONFIRMED`: whether the device confirmed it cleared customer data. Present once release is requested. |

</details>

<details>
<summary><strong>5. ACTIVATION</strong> - One activation or recommission attempt</summary>

Short-lived session kept separate from the device items. Table `HavenTwin`. Wi-Fi credentials, temporary claim keys, grants and plaintext nonces are never stored.

| Field | Type | Required | Description |
|---|---|---|---|
| `PK` | string | Yes | `ACT#<activationId>`. |
| `SK` | string | Yes | Always `SESSION`. |
| `activationId` | string | Yes | Random ID for this attempt, generated by the backend. |
| `sessionType` | string | Yes | `INITIAL_ACTIVATION` or `RECOMMISSION`. |
| `ownerSub` | string | Yes | Cognito `sub` from the validated token. |
| `serialNumber` | string | Conditional | Set after the device is discovered and identified. |
| `observedMacAddress` | string | Conditional | MAC seen during discovery. Must match the factory record. |
| `observedTlsFingerprint` | string | Conditional | Local TLS certificate fingerprint seen during discovery. Must match the factory record. |
| `observedKeyFingerprint` | string | Conditional | Attestation key fingerprint seen during discovery. Must match the factory record. |
| `activationStatus` | string | Yes | Pending, reserved, claim issued, registering, completed, failed or expired. |
| `deviceAuthStatus` | string | Yes | `PENDING`, `VERIFIED` or `FAILED`. A claim is issued only when `VERIFIED`. |
| `challengeHash` | string | Conditional | Hash of the one-time challenge. Present once a challenge is issued. |
| `challengeExpiresAt` | number | Conditional | Challenge expiry, epoch seconds. |
| `challengeConsumedAt` | number | Conditional | When the challenge was used, epoch seconds. Its presence blocks reuse. |
| `verifiedKeyFingerprint` | string | Conditional | Factory key fingerprint that verified the device proof. |
| `deviceProofVerifiedAt` | string | Conditional | When the proof was verified. |
| `grantId` | string | Conditional | ID of the signed activation grant, used to detect replay. |
| `thingRegistrationStatus` | string | Conditional | Progress of AWS registration, used for reconciliation. |
| `certificateId` | string | Conditional | Certificate created during registration. |
| `failureReason` | string | Conditional | Why the attempt failed. |
| `reservationExpiresAt` | string | Yes | When the reservation expires. |
| `GSI1PK` | string | Conditional | `OPEN#ACT`. Present only while the session is open. |
| `GSI1SK` | string | Conditional | Same value as `reservationExpiresAt`. Present with `GSI1PK`. |
| `ttl` | number | Conditional | Deletion time, epoch seconds. Set only on a finished session after AWS resources are reconciled. |
| `createdAt` | string | Yes | When the session started. |
| `completedAt` | string | Conditional | When the session completed. |

</details>

<details>
<summary><strong>6. SCHEDULES</strong> - A device's schedules</summary>

One item holds all of a device's schedules. Deleted on release. Table `HavenTwin`.

| Field | Type | Required | Description |
|---|---|---|---|
| `PK` | string | Yes | `D#<serialNumber>`. |
| `SK` | string | Yes | Always `SCHEDULES`. |
| `scheduleVersion` | number | Yes | Increases on every edit; sent to the device with the schedules. |
| `timeZone` | string | Yes | IANA time zone used for all of this device's schedules. |
| `schedules` | map | Yes | Schedules keyed by `scheduleId`. May be empty. Each entry has the fields below. |
| `schedules.<id>.name` | string | Yes | Name shown to the user. |
| `schedules.<id>.enabled` | boolean | Yes | Whether the schedule is active. |
| `schedules.<id>.recurrence` | string | Yes | `ONCE`, `DAILY` or `WEEKLY`. |
| `schedules.<id>.daysOfWeek` | list of numbers | Conditional | Weekdays the schedule runs on. Required for `WEEKLY`. |
| `schedules.<id>.localTime` | string | Yes | Time of day as `HH:MM` in `timeZone`. |
| `schedules.<id>.operation` | string | Yes | `ON` or `OFF`. |
| `schedules.<id>.startDate` | string | Yes | Date the schedule starts. For `ONCE`, the date it runs. |
| `schedules.<id>.endDate` | string | No | Date after which the schedule expires. |
| `updatedAt` | string | Yes | When the item was last changed. |

</details>

<details>
<summary><strong>7. COMMAND</strong> - Remote command tracking</summary>

One item per remote command, expiring after about 7 days. Table `HavenTwin`.

| Field | Type | Required | Description |
|---|---|---|---|
| `PK` | string | Yes | `D#<serialNumber>`. |
| `SK` | string | Yes | `CMD#<commandId>`. |
| `commandId` | string | Yes | UUID generated by the app once per user action and reused on retries. |
| `ownerSub` | string | Yes | User who issued the command. |
| `commandType` | string | Yes | `relay.set` or `relay.inch`. |
| `requestedState` | string | Conditional | `ON` or `OFF`. Required for `relay.set`. |
| `durationMs` | number | Conditional | Pulse length in milliseconds. Required for `relay.inch`. |
| `commandStatus` | string | Yes | `ACCEPTED`, `ACKNOWLEDGED`, `COMPLETED`, `FAILED` or `TIMED_OUT`. |
| `failureReason` | string | Conditional | Why the command failed. |
| `issuedAt` | string | Yes | When the backend accepted the command. |
| `acknowledgedAt` | string | Conditional | When the device acknowledged it. |
| `completedAt` | string | Conditional | When the device reported completion. |
| `ttl` | number | Yes | Deletion time, epoch seconds. |

</details>

<details>
<summary><strong>8. AUDIT</strong> - Audit trail</summary>

One item per audited event. Table `HavenTwinAudit`.

| Field | Type | Required | Description | Example |
|---|---|---|---|---|
| `PK` | string | Yes | Groups all events of one device: `D#<serialNumber>`. | `D#7K4M2Q8V9P3D6X1Z` |
| `SK` | string | Yes | Sorts events by time and keeps each one unique: `<timestamp>#<eventId>`. | `2026-12-16T08:30:00Z#f4a8ae5a-9d65-44c7-8bb6-3b3380b33b40` |
| `eventType` | string | Yes | What happened. One of the [event types](#audit-event-types) below. | `OWNERSHIP_RELEASE_REQUESTED` |
| `result` | string | Yes | `SUCCESS` or `FAILURE`. | `SUCCESS` |
| `actorType` | string | Yes | Who caused the event: `USER`, `DEVICE`, `SUPPORT` or `SYSTEM` (backend and manufacturing services). | `USER` |
| `actorId` | string | Yes | ID of that actor: a Cognito `sub`, serial number, support user ID or service name. | `3f9c2b7e-1a4d-4c8e-9b2a-6d5e8f7a1c3b` |
| `activationId` | string | No | Related activation, where relevant. | `act_01JABC123` |
| `ownerSub` | string | No | Owner of the device involved, where relevant. | `3f9c2b7e-1a4d-4c8e-9b2a-6d5e8f7a1c3b` |
| `previousState` | string | No | Lifecycle or ownership state before the change. | `CLAIMED` |
| `newState` | string | No | State after the change. | `RELEASE_PENDING` |
| `details` | string | No | Redacted context. Never tokens, private keys, Wi-Fi passwords, claims or grants. | `Owner removed device; reason: resale` |
| `ttl` | number | Yes | When the record expires, epoch seconds. The retention period is for example 1 to 2 years. | `1860568200` (16 December 2028) |

The examples describe one event: an owner requesting release of a device.

### Audit event types

A failed attempt uses the same event type with `result = FAILURE`, and `details` gives the reason. A failed attempt does not change the state.

| `eventType` | Recorded when | `actorType` | State change |
|---|---|---|---|
| `FACTORY_RECORD_CREATED` | A manufactured device is added to inventory | `SYSTEM` | none → `AVAILABLE` |
| `MAC_ADDRESS_REPLACED` | The radio or PCB is replaced | `SUPPORT` | No change |
| `DEVICE_RESERVED` | An activation or recommission reserves the device | `USER` | `AVAILABLE`, `REGISTERED` or `RELEASE_PENDING` → `ACTIVATING` |
| `DEVICE_PROOF_CHECKED` | The device's signed challenge is verified | `DEVICE` | No change |
| `PROVISIONING_CHECKED` | The pre-provisioning hook allows or denies registration | `SYSTEM` | No change |
| `THING_REGISTERED` | The AWS Thing and certificate are created | `SYSTEM` | No change |
| `OWNERSHIP_CLAIMED` | A new owner is committed | `SYSTEM` | `ACTIVATING` → `CLAIMED` |
| `ACTIVATION_FAILED` | An activation or recommission fails (`result = FAILURE`) | `SYSTEM` | `ACTIVATING` → previous status, or `REGISTERED` |
| `ACTIVATION_EXPIRED` | A reservation times out | `SYSTEM` | `ACTIVATING` → previous status, or `REGISTERED` |
| `OWNERSHIP_RELEASE_REQUESTED` | The owner removes the device | `USER` | `CLAIMED` → `RELEASE_PENDING` |
| `OWNERSHIP_RELEASED` | Cleanup is confirmed and the old owner is removed | `DEVICE` | Old ownership → `RELEASED` |
| `RECOVERY_REQUESTED` | Someone asks for a device whose owner has not released it | `USER` or `SUPPORT` | No change |
| `RECOVERY_APPROVED` | Support approves the recovery | `SUPPORT` | `CLAIMED` → `RELEASE_PENDING` |
| `RECOVERY_REJECTED` | Support rejects the recovery | `SUPPORT` | No change |
| `CERTIFICATE_ROTATED` | The operational certificate is replaced | `SYSTEM` or `SUPPORT` | No change |
| `CERTIFICATE_REVOKED` | The operational certificate is revoked | `SYSTEM` or `SUPPORT` | No change |
| `DEVICE_REVOKED` | A compromised device is disabled | `SUPPORT` | Any → `REVOKED` |
| `DEVICE_RETIRED` | A device is permanently removed from service | `SUPPORT` | Any → `RETIRED` |
| `SUPPORT_ACCESS` | Support runs diagnostics or views a customer's device | `SUPPORT` | No change |

Not audited: relay commands (tracked in `COMMAND` items), schedule and setting changes, name changes and connect or disconnect events.

</details>
