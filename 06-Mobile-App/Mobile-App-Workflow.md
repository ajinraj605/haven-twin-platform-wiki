# Mobile App Workflow

## 1. Purpose

This page describes the V1 customer journey in the Haven Twin mobile app: account access, device activation, everyday control, settings, schedules and device release.

The app uses three interfaces:

- **Amazon Cognito** for user authentication.
- **Cloud backend APIs** for device ownership, activation, configuration, schedules and remote control.
- **Device HTTPS API** for SoftAP provisioning and direct control on the home LAN.

## 2. Workflow Overview

```mermaid
flowchart TD
    A[Open app] --> B[Sign in or create account]
    B --> C[Home and device list]
    C --> D{Add a device?}
    D -->|Yes| E[SoftAP discovery and identity check]
    E --> F[Backend activation and device provisioning]
    F --> G[Device appears in Home]
    D -->|No| H[Select existing device]
    G --> H
    H --> I[Device Details and control]
    I --> J[Device Settings]
    I --> K[Schedules when enabled]
    J --> I
    K --> I
```

## 3. Sign-In and Account Access

1. New users register through Amazon Cognito and complete verification when required.
2. Existing users sign in through the Cognito Authorization Code flow with PKCE.
3. The app stores session tokens in platform-protected storage.
4. The app uses the Cognito access token for protected backend requests.
5. The Home screen loads after authentication.

Password recovery, token refresh and sign-out are handled through Cognito's supported flows. The app does not store user passwords.

## 4. Add and Activate a Device

1. User selects **Add Device**. The app creates a pending activation session through the backend.
2. User long-presses the device's physical setup button. The device opens its temporary SoftAP using `HT_<MODEL>_<SERIAL>`.
3. The app discovers the SoftAP and asks the mobile operating system to connect.
4. The app validates the device's local TLS certificate and reads the authoritative serial number, station MAC, model, hardware revision and firmware information from the device-information endpoint.
5. The app submits the discovered identity and activation session to the backend. The user does not type or scan the serial number.
6. The backend checks factory inventory and device eligibility. Production hardware completes the device challenge/proof step before reservation.
7. After authorization, the backend issues the temporary provisioning material. The app transfers it with the Wi-Fi credentials over the validated local HTTPS channel.
8. The device joins the customer's Wi-Fi, registers its permanent AWS IoT certificate and Thing, then reconnects using its permanent identity.
9. The backend verifies AWS registration and commits the device-to-user ownership record. The app displays success and refreshes the device list.

The app shows activation progress from backend status. It must not report success merely because the phone connected to the SoftAP. For the complete security and recovery sequence, see [Device Activation and Claiming](Device-Activation-and-Claiming).

## 5. View and Control a Device

When a user selects a device, the app loads its details, configuration and latest available reported state.

### Operating Modes

The device supports two operating modes, selected in **Device Settings**. The same main button component and placement are used in both modes; only its label, state and action change.

| Mode | Main button action | Scheduling |
|---|---|---|
| `ON_OFF` | Toggles the relay between ON and OFF | Optional; shown only when enabled |
| `INCHING` | Triggers the relay for the configured pulse duration, then returns it to OFF | Not available |

The app must not show a persistent ON/OFF toggle and an inching trigger together.

### Local and Remote Control

- **Local:** When the phone and device share a reachable home LAN, the app discovers the device through its serial-derived mDNS name and sends commands to its authenticated local HTTPS API.
- **Remote:** When local access is unavailable, the app sends the command to the cloud backend. The backend checks ownership and forwards it to the device through AWS IoT Core MQTT.
- **State:** The app updates the display from device-reported state or command events. A command being accepted is not proof that the relay operation completed.

Relay state describes the module's electrical output. It does not confirm the physical position of a gate or other connected equipment.

## 6. Device Settings and Schedules

Device Settings contains the friendly name, location, operating mode, mode-specific options, device information and release action.

Scheduling is optional and is available only in `ON_OFF` mode:

1. User enables scheduling in Device Settings.
2. User creates or edits a schedule with a time, timezone, recurrence and relay action (`ON` or `OFF`).
3. The backend validates and stores the schedule, then publishes a versioned configuration to the device.
4. The device applies and reports the configuration version, then executes the schedule locally.
5. The app displays whether synchronization is pending, successful or failed.

The application database is the source of truth for schedules. The device executes its latest valid synchronized schedule during internet outages, subject to its clock and schedule-validity rules. Existing schedules must not be silently deleted when changing to `INCHING`; the migration behaviour remains a product decision.

## 7. Device Release

1. User selects **Remove / Release Device** in Device Settings and confirms.
2. The app sends an authenticated release request.
3. The backend verifies the current owner, blocks further commands from that owner and starts the release workflow.
4. The device acknowledges release and clears customer-specific Wi-Fi/configuration as defined by the ownership contract.
5. The backend updates the ownership record. The app removes the device after backend confirmation.

A normal ownership release does not automatically delete the AWS IoT Thing or its healthy permanent certificate. See [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning).

## 8. Offline and Error Behaviour

| Condition | App behaviour |
|---|---|
| Internet unavailable, device reachable on LAN | Continue local control |
| Device unreachable locally but online in cloud | Use cloud control |
| Device unavailable through both paths | Show offline/unreachable state |
| Command accepted but not yet completed | Show pending until device event/state update or timeout |
| Activation interrupted | Resume the existing activation session when safe |
| Schedule not synchronized | Keep the saved schedule visible and show sync status |

The app must distinguish local network problems, device connectivity problems and cloud service failures. A cloud outage must not disable a working local LAN path.

## 9. Security Rules

- Use the Cognito access token for protected cloud APIs; backend derives the user from the verified `sub` claim.
- Backend checks device ownership for every device-scoped operation.
- Serial number, MAC address and SSID are identifiers, not credentials.
- Validate local device TLS identity before sending Wi-Fi credentials or provisioning material.
- Never log or persist passwords, access/refresh tokens, private keys or temporary claim material.
- The mobile app does not receive AWS IAM credentials or unrestricted AWS IoT access.

## 10. Related Documents

- [Mobile App](Mobile-App)
- [Mobile App Page Inventory](Mobile-App-Page-Inventory)
- [Mobile App Mockups](Mobile-App-Mockups)
- [Mobile App to Cloud API Reference](Mobile-App-to-Cloud-API-Reference)
- [App Onboarding Flow](App-Onboarding-Flow)
- [Device Activation and Claiming](Device-Activation-and-Claiming)
- [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning)
- [Cloud End-to-End Flow](Cloud-End-to-End-Flow)
- [Cloud Security and Authentication](Cloud-Security-and-Authentication)
