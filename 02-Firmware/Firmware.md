# Firmware

Firmware-specific documentation is split by lifecycle and responsibility.

| Document | Purpose |
|---|---|
| [Firmware Workflow Diagram](Firmware-Workflow-Diagram) | Startup, runtime, local/cloud control and SoftAP workflow |
| [Firmware Workflow](Firmware-Workflow) | Runtime responsibilities and state handling |
| [Factory Provisioning](Factory-Provisioning) | Serial allocation, programming, local TLS identity and factory acceptance |
| [Device Onboarding and Provisioning](Device-Onboarding-and-Provisioning) | Provisioning transport and user experience summary |
| [Device Activation and Claiming](Device-Activation-and-Claiming) | Authoritative end-to-end activation sequence |
| [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning) | Release, reset and recommissioning lifecycle |
| [Firmware Cloud Communication Contract](Firmware-Cloud-Communication-Contract) | Firmware view of MQTT and Shadow contracts |

V1 hardware is the Sonoff RE5V1C / ESP8285 with custom firmware. The product serial is the permanent identity. The SoftAP SSID is `HT_<MODEL>_<SERIAL>` and the app discovers identity automatically without customer entry.
