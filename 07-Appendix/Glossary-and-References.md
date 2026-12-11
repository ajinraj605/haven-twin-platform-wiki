# Glossary and References

## Glossary

| Term | Meaning |
|---|---|
| `serialNumber` | Permanent manufacturer-assigned product identity |
| `macAddress` | Wi-Fi station interface hardware address |
| SoftAP | Temporary Wi-Fi access point hosted by the device for provisioning |
| `HT_<MODEL>_<SERIAL>` | V1 SoftAP SSID and AWS Thing naming convention |
| Local HTTPS server certificate | Per-device certificate used only to authenticate the SoftAP/LAN HTTPS endpoint; the serial is bound in a URI SAN |
| Device-attestation key | Separate per-device signing key used to prove possession during backend challenge-response |
| AWS IoT Thing | Cloud registry resource representing one physical product |
| Thing name | Stable AWS IoT Thing identifier derived from model and serial |
| Fleet Provisioning | AWS mechanism for issuing unique operational device certificates and creating IoT resources |
| Temporary claim | Short-lived AWS provisioning certificate/credential used during activation |
| `certificateOwnershipToken` | AWS token returned with a new certificate and used when calling `RegisterThing` |
| Device Shadow | AWS IoT document with desired and reported state |
| Cognito `sub` | Stable subject identifier for a Cognito user |
| Activation grant | Short-lived backend-signed authorization bound to serial and provisioning session |

## Serialisation Note

V1's 16-character serial is a Haven Twin manufacturer-issued identifier, unique across Haven Twin models. It is not represented as a GS1 key or globally interoperable GS1 identifier. GS1 guidance describes unique serials for product instances and the use of GTIN plus serial where globally interoperable trade-item identification is required.

## Primary References
- [AWS CreateThing API](https://docs.aws.amazon.com/iot/latest/apireference/API_CreateThing.html)
- [AWS IoT Thing policy variables](https://docs.aws.amazon.com/iot/latest/developerguide/thing-policy-variables.html)
- [AWS Fleet Provisioning by trusted user](https://docs.aws.amazon.com/iot/latest/developerguide/provision-wo-cert.html)
- [AWS Fleet Provisioning MQTT API](https://docs.aws.amazon.com/iot/latest/developerguide/fleet-provision-api.html)
- [GS1: serialisation and unique identification](https://support.gs1.org/support/solutions/articles/43000734238-how-does-serialisation-differ-from-unique-identification-in-the-gs1-system-)

- [AWS Fleet Provisioning](https://docs.aws.amazon.com/iot/latest/developerguide/provision-wo-cert.html)
- [AWS provisioning templates](https://docs.aws.amazon.com/iot/latest/developerguide/provision-template.html)
- [AWS pre-provisioning hooks](https://docs.aws.amazon.com/iot/latest/developerguide/pre-provisioning-hook.html)
- [AWS IoT Thing creation](https://docs.aws.amazon.com/iot/latest/developerguide/create-thing.html)
- [AWS IoT security best practices](https://docs.aws.amazon.com/iot/latest/developerguide/security-best-practices.html)
- [AWS API Gateway JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [AWS IoT Device Shadow](https://docs.aws.amazon.com/iot/latest/developerguide/device-shadow-document.html)
- [ESP8266 SoftAP](https://arduino-esp8266.readthedocs.io/en/latest/esp8266wifi/soft-access-point-class.html)
- [ESP8266 BearSSL](https://arduino-esp8266.readthedocs.io/en/latest/esp8266wifi/bearssl-client-secure-class.html)
- [Espressif security FAQ](https://docs.espressif.com/projects/esp-faq/en/latest/software-framework/security.html)
- [Android Wi-Fi network request](https://developer.android.com/develop/connectivity/wifi/wifi-suggest)
- [Apple Wi-Fi configuration](https://developer.apple.com/documentation/networkextension/wi-fi-configuration)
- [Apple NEHotspotConfiguration SSID-prefix initializer](https://developer.apple.com/documentation/networkextension/nehotspotconfiguration)
- [Android WifiNetworkSpecifier](https://developer.android.com/reference/android/net/wifi/WifiNetworkSpecifier.Builder)
