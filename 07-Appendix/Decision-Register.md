# Architecture Decision Register

This register records the current platform baseline and the remaining hardware/implementation validation gates.

## V1 Baseline Decisions

| ID | Decision | V1 baseline | Source |
|---|---|---|---|
| ADR-01 | Canonical product identity | Permanent factory serial number (`serialNumber`), unique across Haven Twin products | [Thing Registry](IoT-Thing-Registry-and-Identity) |
| ADR-02 | Serial format | 16 uppercase Crockford Base32 characters, random 80-bit value, uniqueness enforced by manufacturing service | [Factory Provisioning](Factory-Provisioning) |
| ADR-03 | MAC role | Wi-Fi station MAC stored as secondary `macAddress` attribute | [Database Design](Database-Design) |
| ADR-04 | SoftAP SSID | `HT_<MODEL>_<SERIAL>`; RE5V1C example is 26 ASCII bytes | [Factory Provisioning](Factory-Provisioning) |
| ADR-05 | Label and onboarding | Serial printed for service traceability only; no manual entry, QR code or setup code | [App Onboarding Flow](App-Onboarding-Flow) |
| ADR-06 | Thing name | `HT_<MODEL>_<SERIAL>`; immutable after creation | [Thing Registry](IoT-Thing-Registry-and-Identity) |
| ADR-07 | Thing creation | First successful Fleet Provisioning `RegisterThing` during customer activation | [Device Activation](Device-Activation-and-Claiming) |
| ADR-08 | Factory scope | Assign serial, read MAC, install local HTTPS and device-attestation identities, flash/test firmware and create inventory; no AWS Thing | [Factory Provisioning](Factory-Provisioning) |
| ADR-09 | Onboarding transport | Physical-button-triggered Wi-Fi SoftAP; BLE future scope | [Platform Requirements](Platform-Requirements) |
| ADR-10 | Local provisioning trust | Per-device local TLS identity, separate device-attestation key and backend-signed short-lived activation grant | [Cloud Security](Cloud-Security-and-Authentication) |
| ADR-11 | AWS activation | Fleet Provisioning by trusted user through backend-controlled `CreateProvisioningClaim`, CSR and `RegisterThing` | [Cloud Device Provisioning](Cloud-Device-Provisioning) |
| ADR-12 | Device certificates | Unique local TLS identity, separate device-attestation key and unique AWS operational X.509 certificate; distinct purposes | [Factory Provisioning](Factory-Provisioning) |
| ADR-13 | User identity | Cognito `sub`; no application password table | [Cloud Security](Cloud-Security-and-Authentication) |
| ADR-14 | Ownership | One active owner; authenticated release and recommissioning supported | [Device Ownership](Device-Ownership-and-Deprovisioning) |
| ADR-15 | Commands vs Shadow | One-shot actions use MQTT commands; durable configuration and state use Shadow | [MQTT Contract](IoT-MQTT-Contract) |
| ADR-16 | LAN control | Direct LAN API; independent of cloud connectivity | [Firmware Workflow](Firmware-Workflow) |
| ADR-17 | SQS | Not required for synchronous V1 activation or relay command path | [Cloud](Cloud) |
| ADR-18 | Normal ownership transfer | Retain AWS Thing and healthy AWS certificate; update application owner association | [Device Ownership](Device-Ownership-and-Deprovisioning) |
| ADR-19 | Application database | Amazon DynamoDB, one main table and one audit table | [Database Design](Database-Design) |
| ADR-20 | Shadow data in the database | Not mirrored; the backend reads the Device Shadow. Connectivity is stored from IoT lifecycle events | [Database Design](Database-Design) |

## Identity and Security Clarification

The serial number is the canonical product identifier and is more stable for the product lifecycle than a Wi-Fi interface MAC. It is **not a security credential**. The MAC and SSID are also public metadata. Proof of device identity comes from the per-device local HTTPS server certificate and challenge signature during activation, followed by the unique AWS IoT X.509 certificate for cloud communication.

## Resolved Design Questions

- No customer-entered identifier is required. App discovers the SoftAP by model prefix and obtains the authoritative serial from the authenticated local HTTPS endpoint.
- No setup code or QR is used. The serial printed on the enclosure is a service label only.
- SoftAP uses `HT_<MODEL>_<SERIAL>` and its SSID is not a security control.
- MAC is a network-interface attribute, not the canonical product key.
- The AWS Thing is not created at factory; it is created by `RegisterThing`.

## Validation Gates

| ID | Item | Why validation remains | Required evidence |
|---|---|---|---|
| VAL-01 | Local TLS feasibility | ESP8285 has constrained RAM/flash | Successful local TLS provisioning test on production PCB |
| VAL-02 | Device key protection | ESP8285 flash is readable and lacks flash encryption | Security-owner pilot acceptance or secure-element/MCU migration |
| VAL-03 | Serial/SSID generator | Manufacturing tooling must be implemented | Collision tests, label tests and 32-byte SSID tests |
| VAL-04 | Android/iOS discovery | System prompts, mDNS and local-network permissions vary | Tested app flow on supported OS versions over SoftAP and home LAN |
| VAL-05 | Device local certificate PKI | CA and rotation operations not deployed | Certificate issuance, validation and revocation runbook |
| VAL-06 | AWS Fleet Provisioning | Template, role and hook not deployed | End-to-end test with valid/invalid factory records |
| VAL-07 | ESP8285 CSR/MQTT TLS | Resource fit is hardware-dependent | Successful CSR, certificate registration and reconnect test |
| VAL-08 | DynamoDB design | Item sizes, conditional writes and cost are unproven | Transaction tests and a load and cost estimate |
| VAL-09 | Backend hosting | API Gateway/Lambda is target architecture | Deployment and API contract review |
| VAL-10 | Key rotation and recovery | Operational process required | Tested local cert, AWS cert and KMS key rotation/revocation |
| VAL-11 | Relay safe state | Electrical and load-specific | Electrical validation on final board |
| VAL-12 | Schedule time retention | RTC/time source depends on hardware | Power-loss and offline schedule tests |

## Future Scope

- BLE provisioning on compatible future hardware.
- Shared device roles/member/viewer access.
- Sensors and physical equipment-state feedback.
- SQS for concrete asynchronous workloads.
