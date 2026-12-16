# Mobile App to Cloud API Reference

## 1. Purpose

This page lists the proposed cloud APIs used by the Haven Twin mobile application. It is a concise interface map, not a claim that these routes are already deployed.

Base path: `/v1`

Cloud requests use HTTPS and require a Cognito access token unless marked otherwise. The backend derives the user identity from the verified token and checks device ownership before every device-scoped operation.

## 2. Authentication (Amazon Cognito)

These operations use the Cognito SDK or supported OAuth flow; they are not custom `/v1` backend routes.

| Operation | Cognito action |
|---|---|
| Register account | `SignUp` |
| Verify account | `ConfirmSignUp` |
| Sign in | Authorization Code flow with PKCE |
| Refresh session | Cognito token refresh flow |
| Recover password | `ForgotPassword` and `ConfirmForgotPassword` |
| Sign out | Cognito sign-out / token revocation flow |

The app sends the **access token** to protected backend routes using `Authorization: Bearer <access-token>`. No client secret or AWS credentials are embedded in the app.

## 3. Cloud Backend APIs

### 3.1 User

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/v1/me` | Retrieve the authenticated user's application profile |

### 3.2 Device Activation

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/v1/activations` | Create a pending activation session |
| `POST` | `/v1/activations/{activationId}/device` | Submit identity discovered from the device |
| `POST` | `/v1/activations/{activationId}/challenge` | Request a device-authentication challenge |
| `POST` | `/v1/activations/{activationId}/proof` | Submit the signed device proof |
| `POST` | `/v1/activations/{activationId}/claim` | Request temporary provisioning material after checks pass |
| `GET` | `/v1/activations/{activationId}` | Read activation status and progress |

The challenge/proof steps apply to production hardware with a device-unique bootstrap credential. The current RE5V1C pilot limitations and accepted security controls are defined in [Device Activation and Claiming](Device-Activation-and-Claiming).

### 3.3 Device Management and State

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/v1/devices` | List devices owned by the signed-in user |
| `GET` | `/v1/devices/{deviceId}` | Retrieve device details and configuration |
| `PATCH` | `/v1/devices/{deviceId}` | Update friendly name, location or operating configuration |
| `GET` | `/v1/devices/{deviceId}/state` | Retrieve the latest available reported state |
| `POST` | `/v1/devices/{deviceId}/release` | Start the authenticated ownership-release workflow |

### 3.4 Device Commands

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/v1/devices/{deviceId}/commands` | Submit an ON/OFF or inching command for remote execution |

The command body uses an app-generated `commandId` (a UUID, reused on retries so a command is never sent twice) and a command type. Supported operations follow the device MQTT contract:

- `relay.set` with `requestedState: ON` or `OFF` for `ON_OFF` mode.
- `relay.inch` for `INCHING` mode, using the configured and firmware-validated pulse duration.

The device rejects commands that do not match its configured operating mode and reports the failure. `ACCEPTED` means the backend accepted the request; completion is confirmed by a device event or reported state.

### 3.5 Schedules

Scheduling is available only when the device is in `ON_OFF` mode and scheduling is enabled.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/v1/devices/{deviceId}/schedules` | List schedules |
| `POST` | `/v1/devices/{deviceId}/schedules` | Create a schedule |
| `PATCH` | `/v1/devices/{deviceId}/schedules/{scheduleId}` | Update or enable/disable a schedule |
| `DELETE` | `/v1/devices/{deviceId}/schedules/{scheduleId}` | Delete a schedule |

The backend validates and stores schedule definitions in the application database, increments `scheduleVersion` and sends a versioned configuration to the device. The device reports the version it applied. See [MQTT Topics and Payloads](IoT-MQTT-Contract).

## 4. Local Device Interface (Not Cloud APIs)

Provisioning and LAN control use the device's local HTTPS interface, not the cloud `/v1` API.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/provisioning/device-info` | Read authoritative device identity and provisioning-session details over SoftAP |

The device also provides local HTTPS control and configuration operations for LAN use. Their final route and payload contract must remain aligned with the firmware implementation. The app validates the device certificate and local authorization before sending credentials or commands.

## 5. Common Request and Response Rules

**Protected request header**

```http
Authorization: Bearer <access-token>
Content-Type: application/json
Accept: application/json
```

**Typical HTTP responses**

| Status | Meaning |
|---|---|
| `200` | Request completed |
| `201` | Resource created |
| `202` | Asynchronous operation accepted |
| `204` | Successful operation with no response body |
| `400` | Invalid request |
| `401` | Missing, invalid or expired token |
| `403` | User is not authorized for the resource |
| `404` | Resource not found or not accessible |
| `409` | State conflict, such as an activation reservation conflict |
| `422` | Request conflicts with device configuration, such as schedules in `INCHING` mode |
| `429` | Rate limit exceeded |
| `5xx` | Backend or dependent service failure |

A common error response is proposed:

```json
{
  "error": {
    "code": "DEVICE_NOT_OWNED",
    "message": "The requested device is not available to this account.",
    "requestId": "request-uuid"
  }
}
```

## 6. Backend Responsibilities

- Validate the Cognito access token and derive the user from `sub`.
- Check active ownership before device read, control, configuration, schedule and release operations.
- Validate operating mode and mode-specific settings.
- Keep the application database as the source of truth for device ownership, names, locations and schedules, and the Device Shadow for device settings and reported state.
- Route remote commands through AWS IoT Core; the app does not connect directly to IoT Core.
- Return command acceptance separately from device-reported completion.
- Avoid logging tokens, passwords, Wi-Fi credentials, private keys or temporary provisioning claim material.

## 7. API Status and Open Decisions

All `/v1` routes on this page are **proposed names**. Confirm them with the backend implementation before treating this page as an API specification. Request/response schemas, Cognito scopes, idempotency rules, rate limits and final error codes still need implementation review.

## 8. Related Documents

- [Mobile App](Mobile-App)
- [Mobile App Page Inventory](Mobile-App-Page-Inventory)
- [Mobile App Workflow](Mobile-App-Workflow)
- [App Onboarding Flow](App-Onboarding-Flow)
- [Device Activation and Claiming](Device-Activation-and-Claiming)
- [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning)
- [Cloud End-to-End Flow](Cloud-End-to-End-Flow)
- [Cloud Security and Authentication](Cloud-Security-and-Authentication)
- [Database Design](Database-Design)
- [MQTT Topics and Payloads](IoT-MQTT-Contract)
- [Firmware Cloud Communication Contract](Firmware-Cloud-Communication-Contract)
