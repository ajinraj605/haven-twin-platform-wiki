# Firmware Workflow

## 1. Startup

1. Initialize hardware, relay output to its safe state and core firmware services.
2. Load factory identity: `serialNumber`, model/revision, local HTTPS server certificate and separate device-attestation key.
3. Load saved customer Wi-Fi settings and operational AWS certificate if present.
4. If credentials are valid, attempt Wi-Fi connection. If not, remain unprovisioned and wait for a user-initiated setup action. Do not automatically open SoftAP during boot or because cloud/internet is unavailable.
5. Arm the setup-button event handler only after normal startup and after the button has been observed released.

## 2. Provisioning Mode

- A new physical-button long-press during normal runtime opens a bounded SoftAP window.
- SSID format is `HT_<MODEL>_<SERIAL>`.
- SoftAP provides a local HTTPS device-information and provisioning service.
- Device information includes serial, station MAC, hardware model/revision, firmware version and the device-attestation public-key fingerprint. Local TLS authenticates the HTTPS endpoint; backend challenge-response verifies the separate factory-installed device-attestation key.
- The app validates the local device TLS certificate. Wi-Fi credentials and temporary AWS provisioning material are accepted only with a valid backend-signed grant bound to the device serial and one-time challenge nonce.
- When provisioning succeeds or times out, stop SoftAP and return to normal runtime.
- On the home LAN, advertise `ht-<serial-lowercase>.local` through mDNS and serve the local HTTPS API using the matching DNS SAN in the device certificate. mDNS advertisement, name collision handling, router behaviour and Android/iOS local-network permission behaviour are release-validation items.

## 3. Runtime Services

| Service | Responsibility |
|---|---|
| Relay controller | ON/OFF, inching timer and safe output state |
| LAN API | Local authenticated control and status |
| Wi-Fi manager | Customer network connection and recovery |
| Cloud MQTT client | AWS IoT mutual-TLS connection and reconnect |
| Shadow manager | Desired/reported durable configuration and status |
| Scheduler | Execute last valid synchronized schedule snapshot locally |
| Button manager | Runtime event-driven SoftAP activation and reset/release action |

LAN service must not wait for cloud connection. Cloud MQTT retries independently. The app resolves the device's serial-derived mDNS name and validates the HTTPS DNS SAN before using the LAN API; serial and MAC are never authorization credentials.

## 4. Command Processing

LAN, cloud and schedule triggers use one serialized command handler. Validate command type, source authorization, command ID, duration bounds and current device state. Apply relay operation once, update reported state and acknowledge the result. A relay output state is not proof of the connected equipment's physical state.

## 5. Connectivity and State Synchronization

- Local LAN commands work when phone and device can reach each other, even if internet/AWS is unavailable.
- Cloud commands work when device and AWS IoT Core are connected.
- On cloud reconnect, authenticate with the permanent device certificate, publish current status and reconcile Shadow using versions/revisions.
- A stale cloud `desired` state must not override a newer local operation without an explicit conflict-resolution rule.
- Schedule definitions are stored in the application database and synchronized as versioned configuration. The device executes the latest successfully applied revision locally.

## 6. Ownership Release / Reset

A release request must be authorized by the current owner. Firmware acknowledges the backend-created release session before clearing customer Wi-Fi and customer configuration. Factory identity (`serialNumber`, local HTTPS identity and device-attestation identity) is retained. MAC mapping changes only through audited hardware-service replacement. A normal ownership transfer reuses the existing AWS Thing and operational certificate unless they are revoked or compromised.

## 7. Related Pages

- [Workflow Diagram](Firmware-Workflow-Diagram)
- [Factory Provisioning](Factory-Provisioning)
- [Device Activation and Claiming](Device-Activation-and-Claiming)
- [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning)
- [Firmware Cloud Communication Contract](Firmware-Cloud-Communication-Contract)
