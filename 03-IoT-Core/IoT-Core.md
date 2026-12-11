# AWS IoT Core

AWS IoT Core provides the cloud device registry, per-device X.509 authentication, MQTT message broker, Fleet Provisioning and Device Shadow.

## Authoritative Documents

| Topic | Document |
|---|---|
| Permanent serial identity, MAC attribute, Thing naming and creation timing | [Thing Registry and Device Identity](IoT-Thing-Registry-and-Identity) |
| Desired/reported device state | [Device Shadow](IoT-Device-Shadow) |
| MQTT topics, payloads, QoS and policy scope | [MQTT Topics and Payloads](IoT-MQTT-Contract) |
| Device activation and trusted-user provisioning | [Device Activation and Claiming](Device-Activation-and-Claiming) |

## V1 Baseline

- Canonical product identity: `serialNumber` assigned at factory.
- Wi-Fi station MAC: `macAddress`, a secondary hardware attribute.
- AWS Thing name and MQTT client ID: `HT_<MODEL>_<SERIAL>`.
- One Thing and one operational X.509 certificate per physical device.
- The Thing is created by the provisioning template when `RegisterThing` succeeds during first customer activation.
- Device Shadow starts when the device first writes an accepted Shadow update.
- Cognito user identity and customer ownership remain in the application database, not in the Thing registry.

## Responsibility Boundary

AWS IoT Core authenticates and authorizes device connections. The application backend owns customer accounts, factory inventory, activation reservations and serial-to-Cognito ownership. Serial and MAC are not authentication secrets.
