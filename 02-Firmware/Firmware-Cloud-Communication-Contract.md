# Firmware-to-Cloud Communication Contract

This page is the firmware index for cloud interaction. The authoritative schemas are maintained in the IoT Core pages.

## Device Identity

- `serialNumber`: canonical product identity and source of AWS Thing name.
- `macAddress`: Wi-Fi station interface attribute.
- `thingName`: `HT_<MODEL>_<SERIAL>`; also the MQTT client ID.
- Device authenticates to AWS IoT Core using its unique operational X.509 certificate after Fleet Provisioning.

## Communication Paths

| Path | Use |
|---|---|
| LAN HTTP(S) API | Local commands and status when app and device share reachable LAN |
| MQTT over TLS | Device-to-AWS communication, remote commands, events and status |
| Device Shadow | Durable desired configuration and reported device state |
| SoftAP HTTPS | Initial Wi-Fi configuration and activation material transfer |

## V1 Rules

- LAN control does not depend on AWS connectivity.
- One-shot ON/OFF/inching commands use command topics, not retained Shadow desired state.
- Durable settings and schedule versions use Device Shadow/configuration synchronization.
- MQTT QoS 1 redelivery is handled with command IDs and deduplication.
- Reported relay state is the electrical relay output, not physical equipment feedback.

See [MQTT Topics and Payloads](IoT-MQTT-Contract), [Device Shadow](IoT-Device-Shadow), and [Thing Registry and Device Identity](IoT-Thing-Registry-and-Identity).
