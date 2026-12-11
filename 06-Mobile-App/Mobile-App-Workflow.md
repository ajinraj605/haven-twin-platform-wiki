# Mobile App Workflow

## 1. Purpose

This document describes the complete V1 workflow of the Haven Twin mobile application, including user authentication, device discovery, device activation, device operation, configuration, scheduling and ownership management.

The mobile application communicates with three primary components:

- **Amazon Cognito:** User registration, authentication and token management.
- **Cloud Backend APIs:** User authorization, device management, activation, scheduling and remote device operations.
- **Device Firmware:** Local provisioning and LAN-based device control.

The application supports both cloud-based remote access and direct local LAN communication.

## 2. System Interaction Overview

```mermaid
flowchart TB
    USER[Customer]

    subgraph APP[Haven Twin Mobile Application]
        AUTH[Authentication]
        HOME[Home and Device List]
        ONBOARD[Device Onboarding]
        CONTROL[Device Control]
        SETTINGS[Device Settings]
        SCHEDULE[Schedule Management]
    end

    COG[Amazon Cognito]
    API[Cloud Backend APIs]
    DB[(Application Database)]
    IOT[AWS IoT Core]
    SHADOW[Device Shadow]
    DEVICE[RE5V1C Device]

    USER --> APP
    AUTH <--> COG
    APP <--> API
    API <--> DB
    API <--> IOT
    IOT <--> SHADOW
    DEVICE <--> IOT
    ONBOARD <-->|Local HTTPS over SoftAP| DEVICE
    CONTROL <-->|Local HTTPS over LAN| DEVICE
    SETTINGS --> CONTROL
    SCHEDULE --> API
```

The application uses the cloud backend for authenticated platform operations. Direct local communication is used for device provisioning and LAN control when the device is reachable.

## 3. User Authentication Workflow

### 3.1 Account Registration

1. User opens the Haven Twin application.
2. User selects **Create Account**.
3. App collects the configured registration details.
4. App initiates registration through Amazon Cognito.
5. Cognito processes the registration request.
6. If account verification is required, Cognito sends the verification code through the configured channel.
7. User enters the verification code.
8. Cognito confirms the account.
9. User proceeds to sign in.

### 3.2 User Sign-In

1. User enters their credentials.
2. App initiates the Cognito Authorization Code flow with PKCE.
3. Cognito authenticates the user.
4. Cognito returns the applicable tokens.
5. App stores session material using platform-protected storage.
6. App retrieves the authenticated user's application data.
7. User is redirected to the Home screen.

### 3.3 Session Management

- The access token is used to authenticate requests to the backend.
- The ID token is used for authenticated identity/profile information in the client.
- The refresh token is handled through the Cognito-supported refresh flow.
- Expired or invalid access tokens must not be used for backend requests.
- Sign-out clears locally stored session material and follows the configured Cognito sign-out process.

## 4. Home and Device Discovery

After successful authentication, the user is redirected to the Home screen.

### 4.1 Home Screen

The Home screen displays devices associated with the authenticated user.

Each device entry should contain:

- Device friendly name.
- Hardware model.
- Serial number, where useful.
- Connectivity status.
- Reported relay state.
- Navigation to Device Details and Device Settings.

The application retrieves the user's device list through the backend.

If the user has no registered devices, the application displays an empty state with an **Add Device** action.

### 4.2 Add Device

1. User selects **Add Device**.
2. App creates a pending activation session through the backend.
3. Backend validates the Cognito access token and associates the pending session with the authenticated user's Cognito `sub`.
4. App instructs the user to long-press the physical setup button on the device.
5. Device opens its temporary Wi-Fi SoftAP.
6. App discovers the device using the configured SoftAP naming convention.
7. App requests a connection through the mobile operating system.
8. User approves the Wi-Fi connection when required by Android or iOS.

The customer does not manually enter or scan the device serial number.

### 4.3 Device Identity Confirmation

After connecting to the SoftAP:

1. App connects to the device's local information endpoint.
2. App retrieves the device identity and provisioning information.
3. The response includes the authoritative serial number, station MAC address, hardware model, firmware version, provisioning state and session nonce, as supported by the firmware contract.
4. App displays the discovered device information.
5. App submits the activation session and discovered identity to the backend.
6. Backend checks factory inventory and device eligibility.

The SoftAP SSID is only a discovery hint. The serial number and hardware information returned by the authenticated device-information endpoint are authoritative.

### 4.4 Device Authentication and Reservation

1. Backend verifies the factory inventory record.
2. Backend checks factory test status and device lifecycle status.
3. For production hardware, backend issues a device-authentication challenge.
4. Device signs the challenge using its factory-provisioned device-attestation key.
5. Backend verifies the signature against the factory public-key record.
6. Backend binds the verification result to the activation session and device identity.
7. Backend atomically reserves the device for the authenticated Cognito user.

**RE5V1C pilot limitation:** The current MAC-only pilot does not have an internal hardware trust anchor. MAC matching alone is not cryptographic device authentication. This flow is permitted only under explicit pilot risk acceptance. Production activation requires a verified device-unique bootstrap credential.

### 4.5 Wi-Fi Configuration

1. App displays the available home Wi-Fi configuration options.
2. User selects the intended Wi-Fi network.
3. User enters the Wi-Fi password.
4. App transfers the credentials and authorized provisioning package to the device through the local SoftAP connection.
5. Device validates and stores the configuration.
6. Device connects to the customer's Wi-Fi network.
7. Temporary SoftAP is stopped after successful transfer or bounded timeout.

Wi-Fi credentials must not be sent to the cloud backend or stored in application logs.

The local transfer must use the approved authenticated and encrypted provisioning channel. The current MAC-only pilot transfer has a known security limitation and must not be represented as production-secure.

### 4.6 AWS IoT Registration

After joining the customer's Wi-Fi network:

1. Device connects to AWS IoT Core using the temporary Fleet Provisioning claim.
2. Device generates its permanent private key locally.
3. Device creates a certificate signing request (CSR).
4. Device requests its permanent certificate through the Fleet Provisioning MQTT flow.
5. Device completes `RegisterThing` using the configured provisioning template.
6. AWS invokes the pre-provisioning hook.
7. The hook validates factory eligibility and the active activation reservation.
8. AWS creates the Thing and associates the permanent certificate and IoT policy.
9. Device stores its permanent credentials and removes temporary claim material.
10. Device reconnects using its permanent X.509 identity.

The application polls the backend for activation status.

Backend verifies the AWS IoT Thing and certificate association before committing the ownership association in the application database.

### 4.7 Activation Result

The application displays activation success only after backend confirmation.

On success:

- Device is associated with the authenticated user.
- Device appears in the Home device list.
- User can open Device Details.
- Device configuration and reported state can be retrieved.

On failure:

- Display the appropriate failure reason.
- Preserve the activation session when safe to resume.
- Allow retry without creating duplicate device registrations.
- Require another physical setup-button action if the device has exited provisioning mode and must reopen SoftAP.

## 5. Device Operation Workflow

### 5.1 Device Details

When the user selects a device, the app retrieves its configuration and latest available reported state.

The same main control button UI is used for both operating modes. The configured mode determines the button's action and state presentation.

### 5.2 Operating Modes

The device supports two operating modes:

| Mode | Main control behaviour | Scheduling |
|---|---|---|
| `ON_OFF` | Persistent relay ON/OFF toggle | Optional |
| `INCHING` | Momentary relay trigger for the configured duration, followed by automatic OFF | Not available |

The operating mode is selected in Device Settings.

#### ON/OFF Mode

1. User opens Device Details.
2. App displays the main ON/OFF control.
3. User presses the button.
4. App sends the relay command through the local LAN or cloud backend, depending on reachability.
5. Device processes the command.
6. Device updates its reported relay state.
7. App refreshes the displayed state.

#### Inching Mode

1. User opens Device Details.
2. App displays the same main button component with the **Trigger** action.
3. User presses the button.
4. App sends an inching command.
5. Device activates the relay for the configured duration.
6. Device automatically returns the relay to OFF.
7. App displays the resulting device-reported state.

The app must not display a persistent ON/OFF toggle alongside the inching trigger.

### 5.3 Local and Cloud Control Selection

The application follows a local-first control strategy:

1. Check whether the device is reachable on the same local network.
2. If reachable, use the device's authenticated local HTTPS control interface.
3. If not locally reachable, use the cloud backend when the device and cloud path are available.
4. If neither path is available, show the device as unreachable and retain the appropriate pending/error state.
5. Refresh the displayed state from the device's reported state when communication is restored.

A successful command request does not automatically mean the relay operation succeeded. The app must distinguish command acceptance from device-reported completion.

Relay state represents the electrical output of the module, not the physical position of connected equipment.

## 6. Device Settings Workflow

The Device Settings page provides the following configuration options:

- Friendly name.
- Location or room information.
- Operating mode.
- Scheduling configuration when ON/OFF mode is selected.
- Inching duration when INCHING mode is selected.
- Device information.
- Remove / Release Device.

### 6.1 Changing Operating Mode

1. User opens Device Settings.
2. User selects Operating Mode.
3. App displays `ON_OFF` and `INCHING`.
4. User selects the desired mode.
5. App requests confirmation.
6. App submits the configuration change.
7. Backend validates ownership and updates the application configuration.
8. Configuration is synchronized to the device.
9. Device Details updates the main button behaviour after the new configuration is confirmed.

When switching from ON/OFF to INCHING, the app must explain that scheduling is unavailable in inching mode. Existing schedules must not be silently deleted. Their migration behaviour remains a product decision.

## 7. Scheduling Workflow

Scheduling is an optional feature available only in `ON_OFF` mode.

### 7.1 Enable Scheduling

1. User opens Device Settings.
2. User selects `ON_OFF` mode.
3. User enables scheduling.
4. App submits the configuration update.
5. Backend validates device ownership and configuration.
6. Scheduling becomes available in Device Details.

### 7.2 Create or Edit Schedule

1. User opens the Schedule List.
2. User selects Add Schedule or an existing schedule.
3. App displays the schedule configuration interface.
4. User selects the execution time.
5. User configures recurrence.
6. User selects the relay action: ON or OFF.
7. App validates the schedule.
8. App submits the schedule to the backend.
9. Backend stores the schedule and initiates synchronization with the device.
10. App displays the schedule synchronization result.

### 7.3 Schedule Execution

- The device executes its latest valid synchronized schedule locally.
- Schedules should continue to execute during internet outages, subject to schedule validity and device clock behaviour.
- Changes made in the app must be synchronized to the device.
- The application should indicate whether the latest schedule configuration has been synchronized.

Timezone, recurrence, daylight-saving and conflict-resolution rules must follow the finalized scheduling contract.

## 8. Device Release Workflow

1. User opens Device Settings.
2. User selects Remove / Release Device.
3. App displays a confirmation explaining the ownership effect.
4. User confirms the action.
5. App sends the release request to the backend.
6. Backend verifies the authenticated Cognito `sub` against the active device ownership record.
7. Backend executes the ownership-release workflow.
8. Backend updates the device lifecycle and ownership association.
9. App removes the device from the active device list after backend confirmation.

Removing a device from the app does not automatically mean deleting its permanent AWS IoT Thing or certificate. Physical reset, recommissioning and new-owner activation follow the device ownership and deprovisioning workflow.

## 9. Account Management

The Account section provides:

- Profile information.
- Account settings.
- Session management.
- Sign out.

Cognito remains the source of truth for user authentication. The application database must not duplicate user passwords or Cognito credentials.

## 10. Offline and Error Handling

The application must distinguish between:

| Condition | Expected application behaviour |
|---|---|
| Internet unavailable, device reachable on LAN | Continue local control |
| Device disconnected from Wi-Fi | Show device unreachable |
| Cloud unavailable, device reachable on LAN | Continue local control and defer cloud synchronization |
| Device reachable through cloud only | Use authorized cloud control |
| Both local and cloud paths unavailable | Disable unavailable actions and show connectivity status |
| Command rejected by device | Display command failure |
| Command accepted but state not yet updated | Show pending state until device report or timeout |
| Activation interrupted | Resume the existing activation session when safe |
| Schedule synchronization failed | Retain the saved configuration and show synchronization status |

## 11. V1 Workflow Scope

### Included

- Cognito authentication and session management.
- Device discovery through SoftAP.
- Device identity confirmation.
- Wi-Fi provisioning.
- Device activation and AWS IoT registration.
- Device list and device details.
- ON/OFF and Inching operating modes.
- Optional scheduling in ON/OFF mode.
- Device settings and information.
- LAN and cloud device control.
- Authenticated device release.

### Future Scope

- BLE provisioning for future hardware.
- Device sharing and multi-user access.
- Push notifications.
- OTA firmware management UI.
- Historical analytics and advanced automation.
- Voice assistant integrations.

## 12. Related Documents

- [Mobile App](Mobile-App)
- [Mobile App Page Inventory](Mobile-App-Page-Inventory)
- [Mobile App Mockups](Mobile-App-Mockups)
- [Mobile App to Cloud API Reference](Mobile-App-to-Cloud-API-Reference)
- [App Onboarding Flow](App-Onboarding-Flow)
- [Device Activation and Claiming](Device-Activation-and-Claiming)
- [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning)
- [Cloud Security and Authentication](Cloud-Security-and-Authentication)
- [Database Data Model](Database-Data-Model)
- [Firmware Cloud Communication Contract](Firmware-Cloud-Communication-Contract)