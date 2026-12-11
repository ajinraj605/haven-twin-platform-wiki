# Platform Requirements

## 1. Product Purpose

The Smart Device Management Platform is a general-purpose connected-device control and management system. Gate automation is one supported use case, not the platform's defining scope.

## 2. V1 Hardware Baseline

| Item | V1 baseline |
|---|---|
| Module | Sonoff RE5V1C |
| Wi-Fi SoC | ESP8285 |
| Firmware | Replace stock firmware with platform firmware |
| Output | Single relay / dry-contact output |
| Onboarding | Physical-button-triggered Wi-Fi SoftAP |
| Permanent product identifier | Factory-assigned serial number |

## 3. V1 Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| FR-01 | Relay ON/OFF | Request relay ON or OFF and read the device-reported electrical relay state. |
| FR-02 | Inching | Activate the relay for a validated duration, then deactivate it automatically. |
| FR-03 | Scheduling | App stores schedule definitions; device executes the latest synchronized schedule locally. |
| FR-04 | Cloud control | Accept remote commands through AWS IoT Core when internet connectivity is available. |
| FR-05 | LAN control | Control the device directly over the local network without internet access. |
| FR-06 | Provisioning and claiming | Discover the unit over SoftAP, configure Wi-Fi, register its cloud identity and associate it with an authenticated user. |
| FR-07 | State reporting | Report actual relay output state locally and to AWS IoT Core when cloud connectivity is available. |
| FR-08 | Ownership release | Allow the current owner to release a device through an authenticated backend workflow. |

## 4. Product Identity and Discovery

- `serialNumber` is the canonical product identifier. It is assigned once during manufacturing, is unique within the Haven Twin product registry and remains with the physical product for its lifetime.
- The serial is printed on the enclosure for asset/service traceability and is embedded in the SoftAP SSID. The customer is not asked to type it or scan a label during onboarding. The serial is a stable product identifier, not proof of authenticity.
- The Wi-Fi station MAC is recorded as `macAddress`. It identifies the radio interface and is a secondary hardware attribute, not the product serial.
- V1 SoftAP SSID format is `HT_<MODEL>_<SERIAL>`. The current RE5V1C example is `HT_RE5V1C_7K4M2Q8V9P3D6X1Z`.
- The mobile app discovers the SoftAP by model prefix, connects with mobile OS approval, validates the device's local TLS identity and reads `serialNumber`, `macAddress`, model, hardware revision and firmware version from the device-information endpoint. V1 SoftAP is open and temporary; HTTPS certificate validation and backend challenge/grant authorization protect provisioning data.
- Neither serial, MAC nor SSID is an authentication secret. During activation, local HTTPS is authenticated with a per-device server certificate and a separate device-attestation key proves possession through a backend challenge. After activation, the device authenticates to AWS IoT with its unique operational X.509 certificate.

The serial format and SSID byte-length requirement are defined in [Factory Provisioning](Factory-Provisioning). AWS Thing naming is defined in [Thing Registry and Device Identity](IoT-Thing-Registry-and-Identity).

## 5. Connectivity Behaviour

| Situation | Expected behaviour |
|---|---|
| LAN and internet available | Prefer direct LAN control when the phone can reach the device; cloud remains available for remote access and synchronization. |
| LAN available, internet unavailable | LAN control continues. Cloud MQTT reconnects independently. |
| LAN unavailable, internet available | Local control is unavailable; cloud control can operate if the device and backend are connected. |
| Both unavailable | App control is unavailable. Device-local safety behaviour remains active. |

## 6. Platform Responsibility Boundaries

| Component | Responsibility |
|---|---|
| Device firmware | Relay control, inching, SoftAP, local TLS provisioning endpoint, LAN API, local schedules and AWS IoT MQTT client |
| Mobile application | Cognito sign-in, SoftAP connection, automatic identity discovery, Wi-Fi onboarding, LAN/cloud control |
| Amazon Cognito | User registration, authentication and token issuance |
| Backend APIs | Token validation, authorization, factory-inventory checks, activation reservation, claim issuance and application operations |
| Application database | Factory inventory, serial-to-MAC mapping, activation sessions, user-device association and customer configuration |
| AWS IoT Core | Thing registry, device certificates, MQTT, Fleet Provisioning and Device Shadow |
| AWS KMS | Protect backend activation-grant signing key |

## 7. V1 Scope

**Included:** RE5V1C custom firmware, relay ON/OFF, inching, local schedules, SoftAP Wi-Fi provisioning, one active owner per device, authenticated release/recommissioning, AWS IoT Core, remote control and LAN control.

**Not included:** gate-position/sensor feedback, voice assistant integrations, analytics, arbitrary third-party devices, BLE provisioning on the RE5V1C, multiple-owner sharing and SQS in the synchronous command path.

## 8. Acceptance and Validation

| ID | Requirement | Acceptance evidence |
|---|---|---|
| PL-01 | Serial allocation | Manufacturing service creates a unique 16-character serial and rejects collisions. |
| PL-02 | SoftAP identity | SSID exactly follows `HT_<MODEL>_<SERIAL>` and stays within 32 ASCII bytes. |
| PL-03 | Automatic discovery | App obtains serial without customer entry and verifies it against the device endpoint and local certificate. |
| PL-04 | Secure provisioning | Wi-Fi credentials and temporary AWS claim material are sent only over authenticated TLS. |
| PL-05 | Cloud identity | Thing name is derived from model and serial and is stable across ownership transfer. |
| PL-06 | Device authorization | Each activated device has an individual AWS IoT certificate and least-privilege policy. |
| PL-07 | Future transport | BLE may be added for compatible future hardware without changing the canonical serial identity. |
