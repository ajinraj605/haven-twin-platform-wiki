# Mobile App Page Inventory

## 1. Purpose

This document defines the proposed V1 mobile application screen inventory for the Smart Device Management Platform. It identifies the screens required for user authentication, device discovery and activation, everyday device operation, scheduling, device management and account management.

The inventory is aligned with the V1 platform scope:

- Amazon Cognito user authentication.
- Sonoff RE5V1C onboarding through physical-button-triggered Wi-Fi SoftAP.
- Serial-number-based device identity.
- Relay ON/OFF and inching operation.
- Optional scheduling for ON/OFF operation.
- Local LAN control and cloud-based remote control.

This is a screen inventory, not a final visual design. Navigation, layouts and exact field validation can be refined during UI/UX design.

## 2. Navigation Structure

```text
Smart Device Management App
├── Authentication
│   ├── Welcome / Sign In
│   ├── Create Account
│   ├── Account Verification
│   └── Forgot / Reset Password
│
├── Home
│   ├── Device List
│   ├── Add Device
│   │   ├── SoftAP Discovery
│   │   ├── Device Identity Confirmation
│   │   ├── Wi-Fi Configuration
│   │   ├── Activation Progress
│   │   └── Activation Result
│   │
│   └── Device Details
│       ├── Unified Device Control
│       ├── Schedule List (when enabled)
│       └── Create / Edit Schedule (when enabled)
│
├── Device Settings
│   ├── Operating Mode
│   ├── Schedule Configuration
│   ├── Inching Duration
│   ├── Device Information
│   └── Remove / Release Device
│
└── Account
    ├── Profile
    ├── Account Settings
    └── Sign Out
```

The mobile operating system's Wi-Fi approval interface is not an app-owned page. The app initiates the connection request and handles the result after the user approves or rejects it.

## 3. V1 Screen Inventory

### 3.1 Authentication

| ID | Screen | Purpose and Main Content | Access / Notes |
|---|---|---|---|
| APP-01 | Welcome / Sign In | Authenticate an existing user. Include configured Cognito sign-in fields and password recovery actions. | Signed-out users. |
| APP-02 | Create Account | Register a new platform account using the configured Cognito user-pool attributes. | Signed-out users. |
| APP-03 | Account Verification | Complete the required account verification step, such as entering an email verification code. | Conditional, depending on Cognito configuration. |
| APP-04 | Forgot / Reset Password | Request and complete a password reset through Cognito. | Signed-out users. |

### 3.2 Home and Device Discovery

| ID | Screen | Purpose and Main Content | Access / Notes |
|---|---|---|---|
| APP-05 | Home / Device List | Display devices associated with the signed-in user. Show friendly name, model, connectivity and reported relay state. Provide an Add Device action. | Authenticated users. Show an empty state when no devices are registered. |
| APP-06 | Add Device / SoftAP Discovery | Guide the user to press the physical setup button and discover nearby device SoftAP networks using the `HT_<MODEL>_` prefix. | Customer does not manually enter or scan the serial number. |
| APP-07 | Device Identity Confirmation | Connect to the selected SoftAP, establish a local HTTPS session, validate the local TLS identity and retrieve the authoritative serial number, MAC address, model, hardware revision and firmware version. | Serial entry is not required. SSID is a discovery hint, not an authoritative identity. |
| APP-08 | Wi-Fi Configuration | Allow the user to select their home Wi-Fi network and enter its password. Send credentials to the device over the verified local TLS connection. | Do not log or persist the Wi-Fi password in application storage or analytics. |
| APP-09 | Activation Progress | Display progress for backend eligibility checks, activation reservation, device network connection and AWS IoT registration. | Backend activation status is the source of truth. |
| APP-10 | Activation Result | Display activation success or failure, with suitable retry/resume actions. | Show success only after backend confirmation. |

### 3.3 Device Operation

Each device has one selected operating mode. The mode is configured under Device Settings.

The Device Details page uses the **same button UI and layout** for both ON/OFF and Inching modes. The selected mode determines what happens when the user presses the button.

#### Operating mode configuration

| Setting | Description |
|---|---|
| ON/OFF Switch | The button toggles the relay between persistent ON and OFF states. |
| Inching Switch | The button triggers the relay for a configured duration. The relay automatically returns to OFF after the duration expires. |

Scheduling is an optional feature for ON/OFF mode. It is not a separate operating mode.

#### Unified Device Control UI

| UI Element | ON/OFF Mode | Inching Mode |
|---|---|---|
| Main button | Same button component | Same button component |
| Button action | Toggle relay ON or OFF | Trigger a timed relay activation |
| Button label | ON / OFF, based on reported state | Trigger |
| State display | Shows reported relay state | Shows Ready / Triggering, where supported |
| Automatic relay OFF | Only when commanded or scheduled | After the configured inching duration |
| Schedule access | Available when scheduling is enabled | Not available |

The app must not display a separate persistent ON/OFF toggle alongside the inching trigger. The control remains visually consistent, while its label, state and action adapt to the configured mode.

| ID | Screen | Purpose and Main Content | Access / Notes |
|---|---|---|---|
| APP-11 | Device Details | Display device identity, connectivity, reported state and the unified control button. The button behaviour depends on the selected operating mode. | Authenticated device owner. Prefer direct LAN control when locally reachable; otherwise use cloud control when available. |
| APP-12 | Schedule List | Display configured schedules, their enabled/disabled status and next execution information. | Available only when ON/OFF mode and scheduling are enabled. |
| APP-13 | Create / Edit Schedule | Create, modify, enable, disable or delete a schedule. Configure the time, recurrence and relay action. | Available only when scheduling is enabled. |
| APP-14 | Device Settings | Provide device configuration, including operating mode, scheduling, inching duration, device information and device release. | Accessible from Device Details. |

### 3.4 Device Management

| ID | Screen | Purpose and Main Content | Access / Notes |
|---|---|---|---|
| APP-15 | Device Information | Display serial number, MAC address, hardware model, hardware revision, firmware version and device connectivity information. | Read-only device information unless a field is explicitly configurable. |
| APP-16 | Device Configuration | Configure the device's friendly name and supported device-specific settings. | Authenticated device owner. |
| APP-17 | Remove / Release Device | Allow the current owner to initiate device removal or ownership release. Explain the effect before confirmation. | Backend must verify ownership and execute the release workflow. |

### 3.5 Account

| ID | Screen | Purpose and Main Content | Access / Notes |
|---|---|---|---|
| APP-18 | Profile | Display account information supplied by Cognito or the application backend. | Authenticated users. |
| APP-19 | Account Settings | Provide supported account preferences and security/session options. | Do not duplicate Cognito credential storage in the application database. |
| APP-20 | Sign Out Confirmation | Confirm sign-out when required, clear locally stored session material and return to the signed-out state. | Use platform-protected storage for session tokens and the configured Cognito sign-out flow. |

## 4. Device Settings and Configuration Behaviour

The following configuration options are available under Device Settings.

### 4.1 Operating Mode

The user can choose one of the following modes:

- **ON/OFF Switch:** The main control button toggles the relay between ON and OFF.
- **Inching Switch:** The main control button triggers the relay for a configured duration, after which it automatically turns OFF.

Only one operating mode can be active at a time.

### 4.2 Scheduling

Scheduling is an optional setting available only when the device is configured as an ON/OFF Switch.

When enabled:

- The user can create and manage schedules.
- Schedules can turn the relay ON or OFF.
- The device receives the latest valid schedule configuration.
- The device should execute its synchronized schedules locally, subject to the defined schedule validity and device clock behaviour.

When the device is configured as an Inching Switch, scheduling is unavailable.

### 4.3 Inching Duration

The inching duration defines how long the relay remains activated after the user presses the control button.

- Available only in Inching mode.
- The user can configure the supported duration.
- The configured duration must be synchronized with the device.
- The device automatically returns the relay to OFF after the duration expires.

The permitted duration range and adjustment limits must be defined in the firmware configuration contract.

### 4.4 Changing Operating Mode

When the user changes the operating mode:

1. The app displays the available modes.
2. The user selects the desired mode.
3. The app displays a confirmation explaining the behaviour change.
4. The new configuration is submitted to the backend and synchronized with the device.
5. The Device Details page updates its button behaviour and relevant options after successful configuration.

If scheduling was previously enabled and the user switches to Inching mode, the app must explain what happens to existing schedules. They must not be silently deleted.

## 5. Shared UI States and System Prompts

The following are shared states or system-owned prompts, not separate top-level pages:

- Loading, empty, offline, reconnecting and service-unavailable states.
- Local network access and Wi-Fi connection approval prompts.
- SoftAP not found, multiple matching SoftAPs and connection timeout states.
- Invalid local TLS identity or device information read failure.
- Wi-Fi credentials rejected or device unable to join the home network.
- Cloud registration pending and activation timeout.
- Command pending, command rejected and stale reported state.
- Device offline and synchronization status.
- Schedule save and validation errors.
- Operating mode update and configuration synchronization status.
- Confirmation dialogs for relay actions, schedule deletion and device release.

Error messages must distinguish between a local LAN failure, device offline state, internet/cloud outage and backend service failure.

A cloud outage must not be presented as a loss of LAN control when the phone and device can still communicate locally.

## 6. Key Navigation Flows

### 6.1 First-Time User and Device Activation

1. User opens the app and signs in or creates an account.
2. User selects Add Device from the Home screen.
3. App instructs the user to press the physical setup button.
4. Device starts its temporary SoftAP using `HT_<MODEL>_<SERIAL>`.
5. App discovers the SoftAP and requests a connection through the mobile operating system.
6. App validates the local TLS identity and retrieves the device identity information.
7. App submits the discovered identity with the Cognito access token to the backend.
8. App guides the user through home Wi-Fi configuration and activation progress.
9. App displays the activation result after backend confirmation.

### 6.2 Daily Device Operation

1. User opens Home and selects a device.
2. App opens Device Details and retrieves the latest available device state.
3. The same main control button is displayed regardless of operating mode.
4. In ON/OFF mode, pressing the button toggles the relay.
5. In Inching mode, pressing the button triggers the relay for the configured duration.
6. When the phone can reach the device on the same LAN, the app prefers direct HTTPS control.
7. When local reachability is unavailable, the app uses the cloud control path when available and authorized.

The UI displays device-reported relay state. This is not proof of the physical state or position of connected equipment.

### 6.3 Scheduling

1. User opens Device Settings.
2. User selects ON/OFF mode and enables scheduling.
3. Schedule management becomes available on the Device Details page.
4. User creates or edits a schedule.
5. App validates and submits the schedule configuration.
6. The latest valid schedule configuration is synchronized to the device.
7. The device executes its synchronized schedule locally, subject to schedule validity and device clock behaviour.

### 6.4 Device Release

1. User opens Device Settings and selects Remove / Release Device.
2. App explains the ownership effect and requests confirmation.
3. Backend verifies that the signed-in user is the current owner.
4. Backend performs the device release workflow.
5. App removes the device from the user's active device list after backend confirmation.

## 7. V1 Scope Boundaries

### Included in V1

- Cognito sign-in, account creation, verification when configured and password recovery.
- Home/device list and empty state.
- Automatic SoftAP discovery and local TLS identity validation.
- Device identity display without manual serial entry or QR scanning.
- Wi-Fi configuration and activation progress/result.
- Unified Device Details control UI.
- ON/OFF operating mode.
- Inching operating mode with configurable pulse duration.
- Optional scheduling for ON/OFF mode.
- Device settings and operating-mode selection.
- Device information and friendly-name configuration.
- Authenticated ownership release.
- LAN-first control when locally reachable and cloud control for remote access.

### Future Scope / Not Assumed for V1

- BLE provisioning for compatible future hardware.
- Device sharing and multi-user roles at device level.
- Push notifications and alert inbox, unless separately approved.
- Firmware OTA management UI, unless an OTA release and rollout service is defined.
- Usage analytics, historical charts and advanced automation.
- Voice assistant integrations and third-party device ecosystems.

## 8. Design and Security Rules

- Use the Cognito-authenticated user identity for all owner-scoped backend operations.
- Never treat a serial number, MAC address, Thing name or SoftAP SSID as an authentication credential.
- Never ask the customer to type or scan the serial number during V1 onboarding.
- Validate the device's local TLS identity before sending Wi-Fi credentials or provisioning material.
- Store user tokens only in platform-protected secure storage.
- Do not log tokens, Wi-Fi passwords, activation grants or private keys.
- Enforce authorization in the backend for device read, control, schedule and release operations. Hiding a UI control is not authorization.
- Clearly indicate stale or offline device state.
- Do not present relay state as physical equipment or gate position feedback.
- Keep LAN control independent of cloud connectivity.
- Treat operating-system Wi-Fi approval as a system prompt, not an app screen that can be silently bypassed.
- Keep the main control button visually consistent across operating modes. Change its action and state presentation according to the configured mode.

## 9. Open UI/UX Decisions

The following items require product decisions before implementation:

- Exact Cognito sign-up attributes and verification method.
- Supported Android and iOS minimum versions and SoftAP connection experience.
- Final home dashboard layout and device card content.
- Friendly-name and location field validation.
- Schedule recurrence, timezone, daylight-saving and conflict behaviour.
- Whether operating-mode changes require local device reachability or can be queued through the cloud.
- Behaviour for existing schedules when switching from ON/OFF to Inching mode.
- Allowed inching-duration range and whether users can change it after initial configuration.
- Whether device release requires an additional physical reset step.
- Accessibility, localization and visual design system requirements.

## 10. Related Documents

- [Mobile App](Mobile-App)
- [App Onboarding Flow](App-Onboarding-Flow)
- [Platform Requirements](Platform-Requirements)
- [Device Activation and Claiming](Device-Activation-and-Claiming)
- [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning)
- [Cloud Security and Authentication](Cloud-Security-and-Authentication)
- [Database Data Model](Database-Data-Model)
- [Mobile App Workflow](Mobile-App-Workflow)
- [Mobile App to Cloud API Reference](Mobile-App-to-Cloud-API-Reference)
