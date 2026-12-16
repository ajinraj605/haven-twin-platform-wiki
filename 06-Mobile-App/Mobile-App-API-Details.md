# Mobile App API Details

> **Status:** Proposed API contract for the Haven Twin platform. These examples describe the intended interface; they do not imply that the endpoints are already implemented.

This page explains what each mobile-facing API does, when the app calls it, and the expected request and response.

## 1. API conventions

### Base URL

```text
https://<api-domain>/v1
```

The actual API domain is environment-specific.

### Authentication

The mobile app uses **Amazon Cognito** for user registration, login, email/phone verification, password reset, and token refresh. These are Cognito operations, not custom Haven Twin API endpoints.

For protected Haven Twin API calls, send the Cognito access token:

```http
Authorization: Bearer <cognito_access_token>
Content-Type: application/json
```

The backend identifies the user from the verified token. The app must not send a user ID and expect the backend to trust it.

### Common response and error format

Successful responses use the HTTP status appropriate to the operation and return JSON unless the response is `204 No Content`.

Errors use this structure:

```json
{
  "error": {
    "code": "DEVICE_NOT_FOUND",
    "message": "The device could not be found.",
    "details": {},
    "requestId": "req_01J..."
  }
}
```

The `code` is intended for app logic; `message` is safe to display or map to a user-friendly message. `details` may be empty. Do not display internal stack traces or sensitive backend details.

### Identifier conventions

| Field | Meaning |
|---|---|
| `activationId` | Identifier for one device activation attempt |
| `deviceId` | Identifier for a claimed device; the same value as its `serialNumber` |
| `serialNumber` | Permanent device identity assigned during manufacturing |
| `macAddress` | Network interface address; useful as a factory attribute, but not cryptographic proof of identity |
| `scheduleId` | Identifier for a schedule belonging to a device |

The app discovers the serial number from the device over the local connection. The customer should not have to type it manually.

---

## 2. Account API

### `GET /me` — Get the signed-in user's profile

Returns the profile associated with the Cognito identity in the access token.

**Request**

```http
GET /v1/me
Authorization: Bearer <cognito_access_token>
```

**Response — `200 OK`**

```json
{
  "userId": "usr_01JABC123",
  "email": "user@example.com",
  "displayName": "Alex",
  "accountStatus": "ACTIVE"
}
```

**App use:** Load the account screen and confirm that the signed-in session is valid.

---

## 3. Device activation APIs

Activation links a nearby physical device to the signed-in user's account. The mobile app coordinates the process, but the backend validates device eligibility and ownership.

### `POST /activations` — Start an activation session

Creates a short-lived activation session for the signed-in user.

**Request**

```http
POST /v1/activations
Authorization: Bearer <cognito_access_token>
Content-Type: application/json
```

```json
{}
```

**Response — `201 Created`**

```json
{
  "activationId": "act_01JABC123",
  "status": "CREATED",
  "expiresAt": "2026-12-08T07:30:00Z"
}
```

**App use:** Call when the user starts adding a device. Keep the returned `activationId` for the rest of this activation attempt.

### `POST /activations/{activationId}/device` — Attach the discovered device

Sends the identity information read from the device's local device-info endpoint. The backend checks that the serial number exists and is eligible for activation.

**Request**

```http
POST /v1/activations/act_01JABC123/device
Authorization: Bearer <cognito_access_token>
Content-Type: application/json
```

```json
{
  "serialNumber": "7K4M2Q8V9P3D6X1Z",
  "hardwareModel": "RE5V1C",
  "macAddress": "AA:BB:CC:DD:EE:FF",
  "firmwareVersion": "1.0.0"
}
```

**Response — `200 OK`**

```json
{
  "activationId": "act_01JABC123",
  "device": {
    "serialNumber": "7K4M2Q8V9P3D6X1Z",
    "hardwareModel": "RE5V1C",
    "macAddress": "AA:BB:CC:DD:EE:FF"
  },
  "status": "DEVICE_IDENTIFIED"
}
```

**App use:** Call after connecting to the device SoftAP and reading its identity. Do not treat the serial number or MAC address alone as proof that the device is genuine.

### `POST /activations/{activationId}/challenge` — Request an attestation challenge

Requests a one-time challenge from the backend. The app forwards this challenge to the device over the validated local HTTPS connection.

**Request**

```http
POST /v1/activations/act_01JABC123/challenge
Authorization: Bearer <cognito_access_token>
Content-Type: application/json
```

```json
{}
```

**Response — `200 OK`**

```json
{
  "challengeId": "chl_01JABC123",
  "nonce": "base64url-encoded-random-value",
  "expiresAt": "2026-12-08T07:25:00Z",
  "signatureAlgorithm": "ECDSA_P256_SHA256"
}
```

**App use:** Forward the challenge details to the device's local attestation endpoint. The device signs the challenge using its factory attestation private key. The algorithm shown is a proposed example and must match the algorithm validated for the selected hardware and firmware.

### `POST /activations/{activationId}/proof` — Submit the device's signed proof

Submits the signature produced by the device. The backend verifies it with the public attestation key registered for that serial number.

**Request**

```http
POST /v1/activations/act_01JABC123/proof
Authorization: Bearer <cognito_access_token>
Content-Type: application/json
```

```json
{
  "challengeId": "chl_01JABC123",
  "signature": "base64url-encoded-signature"
}
```

**Response — `200 OK`**

```json
{
  "activationId": "act_01JABC123",
  "deviceAuthStatus": "VERIFIED",
  "status": "DEVICE_VERIFIED"
}
```

**App use:** Continue only when the backend reports `VERIFIED`. A challenge must be short-lived, single-use, and bound to the activation session and serial number. The backend must reject expired or replayed challenges.

### `POST /activations/{activationId}/claim` — Authorize device provisioning and claiming

Requests the next provisioning step after device identity has been verified. The backend checks the activation session, factory record, and ownership rules before authorizing provisioning.

**Request**

```http
POST /v1/activations/act_01JABC123/claim
Authorization: Bearer <cognito_access_token>
Content-Type: application/json
```

```json
{}
```

**Response — `200 OK`**

```json
{
  "activationId": "act_01JABC123",
  "status": "PROVISIONING_AUTHORIZED",
  "deviceId": "7K4M2Q8V9P3D6X1Z",
  "provisioning": {
    "thingName": "HT_RE5V1C_7K4M2Q8V9P3D6X1Z",
    "templateName": "HavenTwinDeviceTemplate",
    "endpoint": "example-ats.iot.region.amazonaws.com",
    "expiresAt": "2026-12-08T07:30:00Z"
  }
}
```

**App use:** Relay only the provisioning information that the device needs through the authenticated local connection. Do not store device private keys or long-lived cloud credentials in the app. The exact provisioning payload and credential-delivery mechanism must match the implemented AWS IoT Fleet Provisioning flow.

### `GET /activations/{activationId}` — Get activation status

Checks the current state of an activation attempt. Use this after a reconnect, timeout, or uncertain provisioning result.

**Request**

```http
GET /v1/activations/act_01JABC123
Authorization: Bearer <cognito_access_token>
```

**Response — `200 OK`**

```json
{
  "activationId": "act_01JABC123",
  "status": "COMPLETED",
  "deviceId": "7K4M2Q8V9P3D6X1Z",
  "serialNumber": "7K4M2Q8V9P3D6X1Z"
}
```

Possible activation statuses include `CREATED`, `DEVICE_IDENTIFIED`, `DEVICE_VERIFIED`, `PROVISIONING_AUTHORIZED`, `PROVISIONING`, `COMPLETED`, `FAILED`, and `EXPIRED`.

**App use:** Display progress and recover the result when the app or network is interrupted.

---

## 4. Device management APIs

### `GET /devices` — List the user's devices

Returns devices owned by the signed-in user.

**Request**

```http
GET /v1/devices
Authorization: Bearer <cognito_access_token>
```

**Response — `200 OK`**

```json
{
  "devices": [
    {
      "deviceId": "7K4M2Q8V9P3D6X1Z",
      "serialNumber": "7K4M2Q8V9P3D6X1Z",
      "name": "Front Gate",
      "hardwareModel": "RE5V1C",
      "mode": "INCHING",
      "status": "ONLINE"
    }
  ]
}
```

The backend reads names and connectivity from the database and `mode` from each device's Shadow. If a Shadow cannot be read, the device is still listed and `mode` is `null`.

**App use:** Populate the device list and home screen. `status` is a connectivity indication, not proof of the physical state of a connected gate or appliance.

### `GET /devices/{deviceId}` — Get device details

Returns the saved details and configuration for one device.

**Request**

```http
GET /v1/devices/7K4M2Q8V9P3D6X1Z
Authorization: Bearer <cognito_access_token>
```

**Response — `200 OK`**

```json
{
  "deviceId": "7K4M2Q8V9P3D6X1Z",
  "serialNumber": "7K4M2Q8V9P3D6X1Z",
  "name": "Front Gate",
  "hardwareModel": "RE5V1C",
  "mode": "INCHING",
  "configuration": {
    "inchingDurationMs": 1000
  },
  "firmwareVersion": "1.0.0"
}
```

**App use:** Load the device details and settings page.

### `PATCH /devices/{deviceId}/config` — Update device configuration

Updates the desired configuration. The backend checks ownership, validates the requested mode and settings, saves the change, and sends it to the device when cloud connectivity is available.

**Request — change the device name and mode**

```http
PATCH /v1/devices/7K4M2Q8V9P3D6X1Z/config
Authorization: Bearer <cognito_access_token>
Content-Type: application/json
```

```json
{
  "name": "Front Gate",
  "mode": "INCHING",
  "inchingDurationMs": 1000
}
```

**Response — `200 OK`**

```json
{
  "deviceId": "7K4M2Q8V9P3D6X1Z",
  "configurationVersion": 12,
  "configuration": {
    "name": "Front Gate",
    "mode": "INCHING",
    "inchingDurationMs": 1000
  },
  "syncStatus": "PENDING"
}
```

**App use:** Show the saved configuration and whether it has synchronized to the device. `PENDING` means the backend saved the desired configuration but the device has not yet acknowledged it.

Rules:
- `mode` is `ON_OFF` or `INCHING`.
- `inchingDurationMs` is applicable to `INCHING`.
- Schedules are supported only in `ON_OFF` mode.
- The backend and device must both validate configuration values.

### `GET /devices/{deviceId}/state` — Get the latest device state

Returns the latest state reported by the device.

**Request**

```http
GET /v1/devices/7K4M2Q8V9P3D6X1Z/state
Authorization: Bearer <cognito_access_token>
```

**Response — `200 OK`**

```json
{
  "deviceId": "7K4M2Q8V9P3D6X1Z",
  "reportedState": {
    "relayState": "OFF",
    "mode": "INCHING"
  },
  "connectivity": "ONLINE",
  "reportedAt": "2026-12-08T07:20:00Z"
}
```

**App use:** Display the most recently reported relay state. The relay state indicates the device's electrical output; it does not confirm the physical position or condition of the connected equipment.

### `POST /devices/{deviceId}/commands` — Send a device command

Sends a relay command to a device. The backend verifies that the user owns the device. The device rejects a command that is not valid for its current mode and reports the failure.

The app generates `commandId` (a UUID) once per user action and sends the same value on every retry. A repeated `commandId` returns the existing status and is not sent to the device again.

**Request — persistent relay control in `ON_OFF` mode**

```http
POST /v1/devices/7K4M2Q8V9P3D6X1Z/commands
Authorization: Bearer <cognito_access_token>
Content-Type: application/json
```

```json
{
  "commandId": "0e8c4c5e-58a6-4e90-a5a0-6a8b65e194e5",
  "command": "SET_RELAY_STATE",
  "state": "ON"
}
```

**Response — `202 Accepted`**

```json
{
  "commandId": "0e8c4c5e-58a6-4e90-a5a0-6a8b65e194e5",
  "status": "ACCEPTED"
}
```

**Request — trigger an inching pulse in `INCHING` mode**

```json
{
  "commandId": "2c43db8e-126b-4f1e-b69f-01d7d65a9a93",
  "command": "TRIGGER_INCHING"
}
```

**Response — `202 Accepted`**

```json
{
  "commandId": "2c43db8e-126b-4f1e-b69f-01d7d65a9a93",
  "status": "ACCEPTED"
}
```

**App use:** Send the action and show a pending state until a device-reported update confirms the result. `202 Accepted` means the command was accepted for processing; it does not mean the relay has already changed.

Valid commands:
- `SET_RELAY_STATE` with `state` equal to `ON` or `OFF`; only for `ON_OFF` mode.
- `TRIGGER_INCHING`; only for `INCHING` mode.

### `POST /devices/{deviceId}/release` — Release a device from the account

Starts the authorized device-release process. The backend checks ownership and applies the defined deprovisioning policy.

**Request**

```http
POST /v1/devices/7K4M2Q8V9P3D6X1Z/release
Authorization: Bearer <cognito_access_token>
Content-Type: application/json
```

```json
{}
```

**Response — `202 Accepted`**

```json
{
  "deviceId": "7K4M2Q8V9P3D6X1Z",
  "status": "RELEASE_REQUESTED"
}
```

**App use:** Ask the user for confirmation before calling this endpoint, then show the release status. Release must not be treated as a factory reset unless the deprovisioning workflow explicitly performs one.

---

## 5. Schedule APIs

Schedules are time-based relay actions. They are supported only when the device is in `ON_OFF` mode. They are not a separate device operating mode.

A schedule uses the user's intended local time and an IANA timezone such as `Asia/Kolkata`. The timezone is stored once per device, so all of a device's schedules share it. The backend should preserve the timezone and recurrence information so recurring schedules continue to follow local clock changes correctly.

### Schedule object

```json
{
  "scheduleId": "sch_01JABC123",
  "name": "Close gate at night",
  "action": "OFF",
  "localTime": "22:00",
  "timeZone": "Asia/Kolkata",
  "recurrence": {
    "type": "WEEKLY",
    "daysOfWeek": ["MON", "TUE", "WED", "THU", "FRI", "SAT", "SUN"]
  },
  "enabled": true
}
```

Supported recurrence types: `ONCE`, `DAILY`, and `WEEKLY`. For `ONCE`, include the applicable local date. For `WEEKLY`, provide one or more weekdays.

### `GET /devices/{deviceId}/schedules` — List schedules

**Request**

```http
GET /v1/devices/7K4M2Q8V9P3D6X1Z/schedules
Authorization: Bearer <cognito_access_token>
```

**Response — `200 OK`**

```json
{
  "schedules": [
    {
      "scheduleId": "sch_01JABC123",
      "name": "Close gate at night",
      "action": "OFF",
      "localTime": "22:00",
      "timeZone": "Asia/Kolkata",
      "recurrence": {
        "type": "DAILY"
      },
      "enabled": true
    }
  ]
}
```

### `POST /devices/{deviceId}/schedules` — Create a schedule

**Request**

```http
POST /v1/devices/7K4M2Q8V9P3D6X1Z/schedules
Authorization: Bearer <cognito_access_token>
Content-Type: application/json
```

```json
{
  "name": "Open gate in the morning",
  "action": "ON",
  "localTime": "06:30",
  "timeZone": "Asia/Kolkata",
  "recurrence": {
    "type": "DAILY"
  },
  "enabled": true
}
```

**Response — `201 Created`**

```json
{
  "scheduleId": "sch_01JDEF456",
  "deviceId": "7K4M2Q8V9P3D6X1Z",
  "status": "SAVED",
  "syncStatus": "PENDING"
}
```

### `GET /devices/{deviceId}/schedules/{scheduleId}` — Get one schedule

**Request**

```http
GET /v1/devices/7K4M2Q8V9P3D6X1Z/schedules/sch_01JDEF456
Authorization: Bearer <cognito_access_token>
```

**Response — `200 OK`**

```json
{
  "scheduleId": "sch_01JDEF456",
  "deviceId": "7K4M2Q8V9P3D6X1Z",
  "name": "Open gate in the morning",
  "action": "ON",
  "localTime": "06:30",
  "timeZone": "Asia/Kolkata",
  "recurrence": {
    "type": "DAILY"
  },
  "enabled": true,
  "syncStatus": "SYNCED"
}
```

### `PATCH /devices/{deviceId}/schedules/{scheduleId}` — Update a schedule

Send only the fields to change.

**Request**

```http
PATCH /v1/devices/7K4M2Q8V9P3D6X1Z/schedules/sch_01JDEF456
Authorization: Bearer <cognito_access_token>
Content-Type: application/json
```

```json
{
  "localTime": "07:00",
  "enabled": false
}
```

**Response — `200 OK`**

```json
{
  "scheduleId": "sch_01JDEF456",
  "status": "UPDATED",
  "syncStatus": "PENDING"
}
```

### `DELETE /devices/{deviceId}/schedules/{scheduleId}` — Delete a schedule

**Request**

```http
DELETE /v1/devices/7K4M2Q8V9P3D6X1Z/schedules/sch_01JDEF456
Authorization: Bearer <cognito_access_token>
```

**Response — `204 No Content`**

No response body.

**Schedule validation rules**
- The device must be owned by the signed-in user.
- The device must be in `ON_OFF` mode.
- `action` must be `ON` or `OFF`.
- The local time, timezone, recurrence, and date fields must be valid.
- The device validates the received schedule before accepting it.
- The app distinguishes a schedule saved in the cloud from one synchronized to the device.
- When the device is offline, synchronization remains pending and is retried when connectivity returns.

---

## 6. Local device APIs

These endpoints are hosted by the device and are called over the local HTTPS connection established during SoftAP onboarding or LAN control. They are **not** cloud API Gateway routes and do not use the Cognito bearer token.

The app must validate the local endpoint and perform the device-attestation flow during activation. Do not treat a matching SSID, serial number, or MAC address as cryptographic authentication.

### `GET /provisioning/device-info` — Read local device identity

**Request**

```http
GET https://<device-local-address>/provisioning/device-info
```

**Response — `200 OK`**

```json
{
  "serialNumber": "7K4M2Q8V9P3D6X1Z",
  "hardwareModel": "RE5V1C",
  "macAddress": "AA:BB:CC:DD:EE:FF",
  "firmwareVersion": "1.0.0",
  "provisioningStatus": "UNCLAIMED"
}
```

**App use:** Identify the nearby device and provide its identity details to the activation API.

### `POST /provisioning/configure-wifi` — Provide the home Wi-Fi details

Sends the Wi-Fi network details to the device after the user selects a network.

**Request**

```http
POST https://<device-local-address>/provisioning/configure-wifi
Content-Type: application/json
```

```json
{
  "ssid": "HomeWiFi",
  "password": "example-password"
}
```

**Response — `202 Accepted`**

```json
{
  "status": "CONNECTING"
}
```

**App use:** Send credentials and show that the device is joining the home network. Wi-Fi passwords must never be logged or included in analytics. The app should expect its SoftAP connection to be lost when the device switches networks.

### `GET /device/state` — Read current local state

**Request**

```http
GET https://<device-local-address>/device/state
```

**Response — `200 OK`**

```json
{
  "relayState": "OFF",
  "mode": "ON_OFF",
  "configurationVersion": 12
}
```

**App use:** Read state while the phone and device share a reachable local network, including when internet access is unavailable.

### `POST /device/relay` — Set relay output locally

For `ON_OFF` mode only.

**Request**

```http
POST https://<device-local-address>/device/relay
Content-Type: application/json
```

```json
{
  "state": "ON"
}
```

**Response — `200 OK`**

```json
{
  "relayState": "ON"
}
```

**App use:** Control the relay locally without routing the command through the cloud.

### `POST /device/inching` — Trigger a local inching action

For `INCHING` mode only. The device activates the relay for its configured inching duration and then turns it off.

**Request**

```http
POST https://<device-local-address>/device/inching
Content-Type: application/json
```

```json
{}
```

**Response — `202 Accepted`**

```json
{
  "status": "PULSE_STARTED",
  "durationMs": 1000
}
```

**App use:** Trigger a momentary relay pulse over the local network.

### `GET /device/config` — Read local configuration

**Request**

```http
GET https://<device-local-address>/device/config
```

**Response — `200 OK`**

```json
{
  "configurationVersion": 12,
  "mode": "INCHING",
  "inchingDurationMs": 1000
}
```

### `PATCH /device/config` — Update local configuration

**Request**

```http
PATCH https://<device-local-address>/device/config
Content-Type: application/json
```

```json
{
  "mode": "ON_OFF"
}
```

**Response — `200 OK`**

```json
{
  "configurationVersion": 13,
  "mode": "ON_OFF"
}
```

**App use:** Apply permitted settings locally. The device must validate every configuration update and maintain a configuration version so the app and cloud can identify which configuration is current.

---

## 7. Common HTTP status codes

| Status | Meaning | Typical app behaviour |
|---|---|---|
| `200 OK` | Request completed | Display returned data |
| `201 Created` | Resource created | Store returned identifier |
| `202 Accepted` | Operation queued or started | Show pending/progress state |
| `204 No Content` | Completed with no response body | Update the UI |
| `400 Bad Request` | Invalid request data | Show validation message |
| `401 Unauthorized` | Missing, expired, or invalid token | Refresh session or sign in again |
| `403 Forbidden` | User is not allowed to perform the action | Show access-denied message |
| `404 Not Found` | Resource does not exist or is unavailable to the user | Refresh the relevant screen |
| `409 Conflict` | State conflict, such as an already-claimed device or wrong operating mode | Explain the conflict |
| `410 Gone` | Activation or challenge expired | Restart activation |
| `422 Unprocessable Entity` | Valid JSON but invalid business rule | Show the specific validation error |
| `429 Too Many Requests` | Rate limit reached | Retry after the permitted delay |
| `500/502/503` | Server or dependency failure | Show temporary error and allow retry |

Example mode conflict:

```json
{
  "error": {
    "code": "COMMAND_NOT_ALLOWED_IN_MODE",
    "message": "SET_RELAY_STATE is not allowed when the device is in INCHING mode.",
    "details": {
      "currentMode": "INCHING",
      "allowedCommand": "TRIGGER_INCHING"
    },
    "requestId": "req_01J..."
  }
}
```

## 8. App integration rules

1. Use Cognito for user authentication. Send the access token to protected cloud APIs.
2. Use the local HTTPS interface for device discovery, onboarding, and LAN control.
3. Use backend activation APIs to verify the device and authorize claiming. Do not let the app decide that a serial number or MAC address proves authenticity.
4. Use cloud device APIs for account management and remote control. The mobile app does not connect directly to AWS IoT Core for normal V1 cloud control.
5. Treat `202 Accepted` as pending, not as proof that a command or configuration has been applied.
6. Display the difference between desired configuration, device-reported configuration, and last reported relay state.
7. The same main control button is used in both modes: persistent ON/OFF in `ON_OFF`, momentary pulse in `INCHING`.
8. Schedules are available only in `ON_OFF`. Automation rules are outside the V1 schedule API and remain future scope.

## 9. Items to finalize before implementation

- Confirm the API base domain, API Gateway routes, and exact response envelope.
- Confirm the attestation signature algorithm and canonical payload format supported by the selected firmware.
- Finalize the AWS IoT Fleet Provisioning credential/grant exchange. The app must not retain long-lived device credentials.
- Finalize local HTTPS certificate validation and the local attestation endpoint used to sign challenges.
- Define exact schedule date fields, daylight-saving behaviour, conflict handling, and schedule limits.
- Define command acknowledgement, timeout, retry, and idempotency behaviour.

## Related pages

- [Mobile App](Mobile-App)
- [Mobile App Workflow](Mobile-App-Workflow)
- [App Onboarding Flow](App-Onboarding-Flow)
- [Mobile App to Cloud API Reference](Mobile-App-to-Cloud-API-Reference)
- [Schedules and Automation Rules](Schedules-and-Automation-Rules)
- [Device Activation and Claiming](Device-Activation-and-Claiming)
- [Firmware Cloud Communication Contract](Firmware-Cloud-Communication-Contract)
- [Cloud End-to-End Flow](Cloud-End-to-End-Flow)
