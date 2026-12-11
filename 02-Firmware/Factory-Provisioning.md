# Factory Provisioning

## 1. Purpose and Boundary

Factory provisioning assigns permanent product identity, programs the RE5V1C, installs its local provisioning trust material, creates the factory inventory record and runs acceptance tests. It is separate from customer activation and AWS IoT registration.

**Factory does not create the customer's AWS IoT Thing, attach the permanent AWS IoT certificate or store customer Wi-Fi credentials.** The Thing and operational AWS certificate are created during first customer activation through AWS IoT Fleet Provisioning.

## 2. Device Identity Format

| Field | V1 definition |
|---|---|
| `serialNumber` | Canonical product identifier, permanent for the physical product |
| Format | 16 uppercase Crockford Base32 characters representing 80 random bits |
| Assignment | Manufacturing service generates it from a cryptographically secure random source |
| Uniqueness | Unique constraint across all Haven Twin products; collision causes regeneration |
| Printed label | Print the serial number for service/asset traceability; do not print MAC, QR onboarding data, setup code or Wi-Fi credentials |
| Customer onboarding | No manual serial entry, QR scan or setup-code entry |
| `macAddress` | Wi-Fi station MAC read from ESP8285; secondary hardware attribute |

Example serial: `7K4M2Q8V9P3D6X1Z`.

This 16-character Crockford Base32 format is the Haven Twin manufacturer serial-allocation policy, not a claim of compliance with a universal numbering standard. The serial must be unique across the complete Haven Twin product portfolio, immutable for the lifetime of the physical product, auditable to its manufacturing record and never recycled after scrap or retirement. A database uniqueness constraint is mandatory even though the random value has 80 bits of entropy.

GS1 serialization practice also assigns unique serials to individual product instances and supports randomly generated serial values. GS1 global trade-item identification normally combines a GTIN (product-class identifier) with a serial number (instance identifier). V1 uses Haven Twin's internal serial scheme and does not claim to be a GS1 SGTIN. If supply-chain interoperability later requires GS1 identification, assign a licensed GTIN per product class and represent the pair as a GS1 identifier.

The serial is an identifier, not a secret, password or proof of ownership. It is intentionally visible on the enclosure and broadcast in the SoftAP SSID. The backend challenge nonce mentioned in activation documents is generated and consumed automatically by software; it is not a printed setup code and is never entered by the customer. A random non-sequential value reduces easy enumeration but must never be used as an authentication factor.

## 3. SoftAP Naming Convention

V1 SSID format:

```text
HT_<MODEL>_<SERIAL>
HT_RE5V1C_7K4M2Q8V9P3D6X1Z
```

- `<MODEL>` is a short uppercase ASCII model code. RE5V1C uses `RE5V1C`. With the 16-character serial, keep the model code to 12 characters or fewer.
- `<SERIAL>` is the 16-character factory serial.
- The current SSID is 26 ASCII bytes. ESP8266/ESP8285 SoftAP SSIDs are limited to 32 characters; keep approved model codes short enough that the complete SSID remains within this limit.
- The SSID is public broadcast information. It helps the app discover and distinguish the setup network; it is not a credential.
- V1 SoftAP is open and temporary; it has no shared or printed passphrase. HTTPS with the per-device local certificate and the backend challenge/grant protocol protect provisioning data.
- Firmware opens SoftAP only after a new physical-button long-press during normal runtime. The SSID is disabled when the setup window ends.

## 4. Programming and Personalization Method

| Item | Method |
|---|---|
| Programming interface | UART serial programming pads; verify padout on the exact PCB revision |
| Firmware transfer | ESP8285 ROM serial download mode using a controlled production fixture |
| Serial allocation | Manufacturing service generates a random 80-bit serial and enforces uniqueness |
| MAC acquisition | Read the Wi-Fi station MAC from the SoC; do not derive or manually overwrite it |
| Local HTTPS server identity | Device-unique TLS key pair and CSR; manufacturing CA issues a certificate used only by the local HTTPS endpoint. Certificate identity includes the device serial in a URI SAN, the SoftAP endpoint address in an IP SAN, and the serial-derived LAN mDNS hostname in a DNS SAN |
| Device-attestation identity | Separate device-unique signing key pair, not reused for TLS. Store the public key/fingerprint in factory inventory; private key signs backend challenge proofs |
| Firmware verification | Program approved image and verify checksum/build identifier |
| AWS identity | Not installed at factory; operational AWS certificate is generated during activation |

Use a fixture with correct 3.3 V UART logic, controlled power, ESD precautions and no connected load. Verify the RE5V1C programming pads against the exact board revision. Never apply 5 V logic to ESP UART pins.

## 5. Data Written to the Device

| Item | Written at factory? | Purpose / handling |
|---|---|---|
| Custom firmware image | Yes | Relay control, SoftAP, local HTTPS API, LAN API and AWS IoT client |
| `serialNumber` | Yes | Permanent product identifier and SoftAP SSID component |
| `hardwareModel` model code / `hardwareRevision` | Yes | Identifies the compatible firmware and board revision |
| Firmware build metadata | Yes | Version and build hash for traceability |
| Wi-Fi station MAC | No manual write | Read from SoC; firmware reports it and factory inventory stores it |
| Local TLS private key | Yes, unique per unit | Used only for the local HTTPS server; never returned to the app or stored in the application DB |
| Local TLS certificate | Yes, unique per unit | Manufacturer-CA certificate; app trusts the issuing root and checks its serial binding |
| Device-attestation private key | Yes, separate and unique per unit | Signs backend challenge payloads; never returned to app/backend |
| Device-attestation public key | No private material; exported to factory inventory | Backend uses it to verify challenge signatures; fingerprint is exposed by device-info for inventory matching |
| Backend activation-grant public key | Yes | Verifies signed, short-lived activation authorization; private signing key remains in AWS KMS |
| AWS IoT endpoint, region and template name | Yes | Public service configuration |
| Amazon Root CA | Yes | Validates the AWS IoT server during MQTT/TLS connection |
| Customer Wi-Fi SSID/password | No | Supplied during customer setup and stored only as needed on device |
| Cognito token/password | No | App/backend user authentication only |
| Temporary AWS provisioning claim | No | Issued after user authorization during activation and transferred over local TLS |
| Permanent AWS IoT certificate/private key | No | Device generates an operational key/CSR during activation; AWS issues the certificate |
| AWS IAM credentials | No | Never embedded in device firmware |
| Setup code / QR secret | No | Not part of this platform's onboarding design |

**Hardware caveat:** the local TLS and device-attestation private keys are software-stored on the RE5V1C/ESP8285. They are unique per unit but not non-exportable. The ESP8285 does not support flash encryption. This is acceptable only for a controlled pilot with recorded risk acceptance; production should use a secure-capable MCU or secure element.

## 6. Factory Inventory Record

The manufacturing API creates one factory inventory record keyed by `serialNumber`. `macAddress` is a unique secondary hardware-lookup field. The serial remains the product identity if a Wi-Fi module or radio board is replaced; any MAC rebinding must be an audited factory/service operation that preserves the previous mapping.

| Field | Example | Rule |
|---|---|---|
| `serialNumber` | `7K4M2Q8V9P3D6X1Z` | Primary product identifier; unique and immutable |
| `macAddress` | `A4:C1:38:12:34:56` | Wi-Fi station MAC read from hardware; unique secondary value |
| `thingName` | `HT_RE5V1C_7K4M2Q8V9P3D6X1Z` | Deterministically derived; stored after AWS registration or computed |
| `hardwareModel` | `RE5V1C` | Required stable uppercase model code |
| `hardwareRevision` | `rev-A` | Required when known |
| `manufacturingBatch` | `2026-11-B01` | Factory traceability |
| `firmwareVersion` | `1.0.0` | Flashed version |
| `firmwareBuildHash` | Release checksum | Exact image traceability |
| `localTlsCertFingerprint` | SHA-256 fingerprint | Public TLS server certificate fingerprint; TLS private key is never stored in DB |
| `deviceAttestationPublicKey` | Public key | Backend verification key for device challenge signatures |
| `deviceAttestationKeyFingerprint` | SHA-256 fingerprint | Binds the reported attestation key to the factory record |
| `factoryTestStatus` | `PASSED` | Unit is not released unless passed |
| `lifecycleStatus` | `AVAILABLE` | Eligible for activation |
| `manufacturedAt` | UTC timestamp | Acceptance timestamp |

## 7. Factory Station Procedure

1. Inspect model, PCB revision and physical condition.
2. Isolate relay output and connect the programming fixture safely.
3. Generate a 16-character random serial through the manufacturing service. Check the global product registry for collision before assignment.
4. Read the Wi-Fi station MAC from the SoC. Validate the address and confirm it is not already assigned to another product record.
5. Generate two distinct device-unique key pairs: a local HTTPS server key and a device-attestation signing key. Prefer generation on-device using a cryptographically secure random source only after the exact ESP8285 SDK/RNG implementation is validated. If it cannot be validated, stop release and use an approved HSM-controlled personalization method with a documented protected transfer path, or move to secure-capable hardware; never use a general-purpose `rand()` generator. Generate the local HTTPS CSR and obtain its certificate from the manufacturing CA. The certificate must bind the serial in a URI SAN (for example `urn:haven-twin:device:<serialNumber>`), the fixed SoftAP endpoint IP in an IP SAN (for example `192.168.4.1`), and the serial-derived LAN hostname in a DNS SAN (for example `ht-7k4m2q8v9p3d6x1z.local`). Firmware advertises that hostname over mDNS when connected to the home LAN. Export only the attestation public key to the factory station and register it with the serial. Never export or log either private key.
6. Flash the approved firmware and write `serialNumber`, model/revision, build metadata, local HTTPS certificate, both local private keys (if generated externally under the approved method), backend grant-verification public key, AWS endpoint/template configuration and public root certificates. When keys are generated on-device, retain them there and export only the required public material. Verify the attestation public key registered in inventory matches the device.
7. Boot and test reporting of serial, MAC, model and firmware. Verify local TLS identity and that the app/test client validates the certificate.
8. Test normal boot, button event handling, open SoftAP SSID format, single-client limit, setup timeout, HTTPS device-info endpoint, TLS identity validation on the SoftAP IP, mDNS hostname advertisement and HTTPS validation on the LAN, Wi-Fi scan, persistent config, watchdog and status LEDs.
9. Test relay ON, OFF and inching using an isolated fixture and approved limits.
10. Print the serial number on the enclosure for service and asset traceability, alongside any legally required product/safety markings. The serial is the only onboarding-related identifier printed. Do not print the MAC address, QR onboarding data, setup code or Wi-Fi credentials. The customer never enters or scans the serial. The SSID is automatically derived from the model code and the same serial.
11. Submit serial, MAC, hardware, local TLS certificate fingerprint, attestation public key/fingerprint, firmware build, batch and test result to the manufacturing API. Set `lifecycleStatus=AVAILABLE` only after all required tests pass.
12. Release the unit only when its on-device identity and inventory record match.

## 8. AWS Resources After Factory Provisioning

| Resource | Created at factory? | Creation point |
|---|---|---|
| Factory inventory record | Yes | Manufacturing API after passing tests |
| Manufacturing CA local HTTPS server certificate | Yes | Factory personalization |
| AWS Fleet Provisioning template | No; environment-level | Cloud infrastructure deployment |
| AWS IoT Thing | No | First successful `RegisterThing` during customer activation |
| Permanent AWS IoT device certificate | No | Activation, from device-generated CSR |
| AWS IoT device policy attachment | No | Fleet Provisioning template during activation |
| Device Shadow document | No | First accepted Shadow update |
| Cognito user ownership association | No | Backend finalizes after verified AWS registration |

## 9. Manufacturing Services and Controls

- **Manufacturing station:** controlled UART fixture, firmware verification and hardware test.
- **Manufacturing API:** serial allocation, uniqueness enforcement, inventory creation and audit records.
- **Application DB:** factory inventory and lifecycle state. Physical database engine remains a deployment decision.
- **Manufacturing CA:** issues per-unit local HTTPS server certificates. AWS Private CA is a candidate managed implementation; selection, cost and operational policy require approval.
- **AWS KMS:** protects the backend activation-grant signing key. The private signing key is never written to the device.
- **AWS IoT Core:** no per-device Thing is created at manufacturing time.

Do not store private keys, temporary claim material, user passwords or customer Wi-Fi passwords in factory inventory. Restrict UART access after acceptance and retain firmware image hashes and station audit trails.

## 10. Factory Acceptance Criteria

- Serial is unique, 16-character uppercase Crockford Base32, written to device and printed accurately.
- Station MAC is read from hardware and uniquely mapped to the serial.
- The device-information endpoint reports the exact factory inventory identity. The same local TLS certificate validates on the SoftAP IP and serial-derived LAN mDNS hostname.
- The open SoftAP SSID matches `HT_<MODEL>_<SERIAL>` and is no longer than 32 ASCII bytes. The provisioning window, station limit and request rate limits are enforced.
- Local TLS certificate is valid and bound to the serial; app validation succeeds.
- The device-attestation public key in factory inventory matches the device and verifies a fresh challenge signature; the local TLS and attestation keys are distinct.
- SoftAP can be opened only by a new physical-button long-press after normal startup.
- No customer Wi-Fi credentials, AWS IAM keys or AWS permanent client key are present.
- Relay, button, watchdog and persistent configuration tests pass.
- Inventory status changes to `AVAILABLE` only after mandatory tests pass.

## 11. Production Release Gate

ESP8285 flash is readable and does not support flash encryption. The local TLS, device-attestation and operational private keys can be copied by an attacker with physical access. For production, use a secure-capable MCU with protected key storage or a secure element, and validate secure boot, firmware signing, debug lockout, TLS, CSR generation, provisioning-data protection and recovery on the exact PCB. Do not claim hardware-backed key protection on the RE5V1C without evidence.

### References

- [ESP8266 SoftAP API and SSID limit](https://arduino-esp8266.readthedocs.io/en/latest/esp8266wifi/soft-access-point-class.html)
- [ESP8266 BearSSL TLS support](https://arduino-esp8266.readthedocs.io/en/latest/esp8266wifi/bearssl-client-secure-class.html)
- [Apple Wi-Fi configuration](https://developer.apple.com/documentation/networkextension/wi-fi-configuration)
- [Android Wi-Fi NetworkSpecifier](https://developer.android.com/reference/android/net/wifi/WifiNetworkSpecifier.Builder)
- [Espressif security FAQ](https://docs.espressif.com/projects/esp-faq/en/latest/software-framework/security.html)


## SSID Length Rule
The SSID is ASCII and must be no longer than 32 bytes. For V1, `HT_` (3 bytes) + `RE5V1C` (6 bytes) + `_` (1 byte) + the 16-character serial (16 bytes) produces a 26-byte SSID. The manufacturing release test rejects any model-code/serial combination that exceeds 32 bytes.

