# Device Onboarding and Provisioning

## Purpose

This page summarizes the customer-facing provisioning method. Detailed manufacturing steps are in [Factory Provisioning](Factory-Provisioning), and the authoritative activation sequence is in [Device Activation and Claiming](Device-Activation-and-Claiming).

## V1 Provisioning Method

- Transport: physical-button-triggered Wi-Fi SoftAP.
- SSID: `HT_<MODEL>_<SERIAL>`, for example `HT_RE5V1C_7K4M2Q8V9P3D6X1Z`.
- The app discovers the SSID by model prefix, joins it with mobile OS approval and reads the identity from an authenticated HTTPS endpoint.
- BLE is future scope for compatible future devices only.

## V1 SoftAP Network Security

The V1 SoftAP is an open, temporary access point so the customer does not need a printed or manually entered network password. It is not a trusted channel by itself. The device exposes only the provisioning service during the button-initiated setup window, limits concurrent clients and rate-limits requests. All device-information and credential-transfer traffic uses HTTPS with per-device certificate validation. No Wi-Fi credentials or AWS claim material is sent before the app validates the device identity and the backend authorizes the activation.

## Information Discovered Automatically

| Field | Source |
|---|---|
| `serialNumber` | Verified local device-info endpoint; SSID is only a discovery hint |
| `macAddress` | Wi-Fi station interface reported by firmware |
| `hardwareModel` | Factory-programmed device configuration |
| `hardwareRevision` | Factory-programmed device configuration |
| `firmwareVersion` | Running firmware |
| Local device certificate | TLS handshake; verified against manufacturer trust root |

The enclosure serial is for service traceability. The customer is not required to enter it, scan a QR code or provide a setup code.

## Provisioning Data Protection

The temporary SoftAP is only a local transport. The device-information and credential-transfer endpoints use HTTPS with a device-specific local TLS certificate. A separate attestation key signs the backend challenge; the backend verifies it using the factory-stored public key. The app verifies the certificate identity before sending Wi-Fi credentials or temporary AWS claim material. The backend issues a short-lived signed activation grant bound to serial, activation ID and a one-time backend challenge nonce.

The exact TLS memory profile and key protection must be proven on the ESP8285. Do not fall back to sending credentials over plain HTTP if TLS is not feasible; use a secure-capable hardware revision instead.

## Related Pages

- [Factory Provisioning](Factory-Provisioning)
- [Device Activation and Claiming](Device-Activation-and-Claiming)
- [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning)
- [App Onboarding Flow](App-Onboarding-Flow)
