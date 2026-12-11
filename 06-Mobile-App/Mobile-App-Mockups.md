# Mobile App Mockups

This page contains concept snapshots for the V1 Haven Twin mobile application. The visual language uses the supplied company logo and its navy/teal brand colors.

> **Design status:** These are illustrative wireframe-style mockups for discussion and wiki reference, not final production UI specifications. Sample identities and account details are placeholders.

## 1. Authentication

![Authentication screens](https://raw.githubusercontent.com/wiki/ajinraj605/haven-twin-platform-wiki/assets/01-authentication.png)

Covers sign-in, account creation, account verification and password recovery (APP-01 to APP-04).

## 2. Home and Device Onboarding

![Home and onboarding screens](https://raw.githubusercontent.com/wiki/ajinraj605/haven-twin-platform-wiki/assets/02-onboarding.png)

Covers the device list, SoftAP discovery, device identity confirmation and Wi-Fi configuration (APP-05 to APP-08).

## 3. Activation and Device Control

![Activation and control screens](https://raw.githubusercontent.com/wiki/ajinraj605/haven-twin-platform-wiki/assets/03-activation-and-control.png)

Covers activation progress/result and the unified Device Details control (APP-09 to APP-11).

### Unified Control Behaviour

The Device Details page uses the **same main button UI** for both operating modes:

- **ON/OFF mode:** The button toggles the relay between persistent ON and OFF states.
- **Inching mode:** The same button triggers the relay for the configured pulse duration, after which the relay returns to OFF.

The selected mode changes the button's action, label and state presentation. It does not create a separate control page or introduce a second button.

## 4. Device Settings and Scheduling

![Settings and scheduling screens](https://raw.githubusercontent.com/wiki/ajinraj605/haven-twin-platform-wiki/assets/04-device-settings-and-schedules.png)

Covers device settings, operating-mode selection, schedule list and schedule editor (APP-12 to APP-14).

Scheduling is an optional feature available only in ON/OFF mode. It is not a third operating mode.

## 5. Device Management and Account

![Device management and account screens](https://raw.githubusercontent.com/wiki/ajinraj605/haven-twin-platform-wiki/assets/05-management-and-account.png)

Covers device information, ownership release, profile and account settings (APP-15, APP-17 to APP-19).

## 6. Configuration and Session

![Configuration and session screens](https://raw.githubusercontent.com/wiki/ajinraj605/haven-twin-platform-wiki/assets/06-configuration-and-session.png)

Covers device configuration and sign-out (APP-16 and APP-20).

## Related Pages
- [Mobile App Workflow](Mobile-App-Workflow)
- [Mobile App to Cloud API Reference](Mobile-App-to-Cloud-API-Reference)

- [Mobile App](https://github.com/ajinraj605/haven-twin-platform-wiki/wiki/Mobile-App)
- [App Onboarding Flow](https://github.com/ajinraj605/haven-twin-platform-wiki/wiki/App-Onboarding-Flow)
- [Platform Requirements](https://github.com/ajinraj605/haven-twin-platform-wiki/wiki/Platform-Requirements)
- [Device Activation and Claiming](https://github.com/ajinraj605/haven-twin-platform-wiki/wiki/Device-Activation-and-Claiming)
- [Cloud Security and Authentication](https://github.com/ajinraj605/haven-twin-platform-wiki/wiki/Cloud-Security-and-Authentication)