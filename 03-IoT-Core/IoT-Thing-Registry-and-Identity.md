# IoT Thing Registry and Device Identity

## 1. Identity Model

| Field | Meaning | Authority |
|---|---|---|
| `serialNumber` | Permanent product-level identifier | Manufacturing service and factory inventory |
| `macAddress` | Wi-Fi station interface MAC | Hardware and factory inventory |
| `hardwareModel` | Stable uppercase model code used in the SSID and Thing name (for example `RE5V1C`) | Factory inventory |
| `hardwareRevision` | PCB/hardware revision | Factory inventory |
| `thingName` | Stable AWS IoT Thing name | Derived from model and serial |

`hardwareModel` is a short, stable uppercase model code (not a marketing description) used in the discovery SSID and Thing name. `serialNumber` is the canonical product identity for the lifetime of the physical product. `macAddress` is a secondary network-interface attribute and may be updated through an audited service process if the radio/PCB is replaced. Neither value is a secret or authentication credential.

## 2. Serial Number Format and SoftAP SSID

Factory assigns a unique 16-character uppercase Crockford Base32 serial using the alphabet `0123456789ABCDEFGHJKMNPQRSTVWXYZ`. Each character carries five bits, so the serial represents 80 random bits. For RE5V1C:

```text
serialNumber = 7K4M2Q8V9P3D6X1Z
softApSsid   = HT_RE5V1C_7K4M2Q8V9P3D6X1Z
thingName    = HT_RE5V1C_7K4M2Q8V9P3D6X1Z
```

The current SoftAP SSID is 26 ASCII bytes and remains within the 32-octet SSID limit. Approved model codes must be no longer than 12 ASCII characters so the complete `HT_<MODEL>_<SERIAL>` value remains within 32 bytes. The 16-character serial is an internal Haven Twin identifier; this convention does not by itself claim GS1 identification-key or SGTIN compliance. If GS1 supply-chain identification is later required, assign/associate the relevant GS1 product key and instance serial under the applicable GS1 rules.

The mobile app discovers the SoftAP using the model prefix `HT_<MODEL>_` and obtains the authoritative serial through the authenticated local HTTPS device-information endpoint. The serial is not manually entered or scanned. The serial is printed on the enclosure for service traceability, but the customer never enters or scans it. After discovery, the app may display it for visual confirmation.

## 3. AWS Thing Naming

Use the same deterministic string for AWS `thingName` and MQTT client ID:

```text
thingName = "HT_" + MODEL_CODE + "_" + serialNumber
```

AWS IoT Thing names cannot be changed after creation. This convention is therefore stable for the physical unit and independent of customer ownership. Do not include customer names, addresses, email addresses or location data in the name.

## 4. Thing Attributes

V1 does not associate a Thing Type. AWS `CreateThing` accepts up to three attribute name/value pairs in this baseline, so V1 uses only:

| Attribute | Example | Source |
|---|---|---|
| `serialNumber` | `7K4M2Q8V9P3D6X1Z` | Factory inventory |
| `macAddress` | `A4:C1:38:12:34:56` | Factory inventory / device endpoint |
| `hardwareModel` | `RE5V1C` | Factory inventory |

`hardwareRevision`, manufacturing batch, firmware build hash and local TLS certificate fingerprint stay in the application factory inventory. Firmware version and live connectivity are dynamic and belong in Shadow reported state or status events.

## 5. When the AWS Thing Is Created

The Fleet Provisioning template is an environment-level resource deployed before customer installations. It does not create per-device Things during manufacture.

The per-device Thing is created during first customer activation:

1. Factory assigns and writes serial, reads MAC, installs the local HTTPS certificate and separate device-attestation key, and creates factory inventory.
2. Customer signs in and opens SoftAP through a physical-button long-press.
3. App discovers SSID `HT_<MODEL>_<SERIAL>` and verifies local TLS identity and device-info values.
4. Backend validates user, factory record, local TLS certificate and device-attestation challenge proof, then reserves `serialNumber`.
5. Backend obtains a temporary claim using `CreateProvisioningClaim` under its restricted IAM role.
6. Device joins customer Wi-Fi, generates an operational key/CSR and requests its permanent AWS certificate.
7. Device calls `RegisterThing`. AWS validates the pre-provisioning hook and applies the provisioning template.
8. The template creates the Thing named `HT_<MODEL>_<SERIAL>`, associates the operational certificate and attaches the device policy.

The successful `RegisterThing` operation is the Thing creation point. The Device Shadow document is initialized by the first accepted Shadow update.

## 6. Lifecycle States

| Application lifecycle status | Meaning |
|---|---|
| `AVAILABLE` | Factory accepted; not yet claimed |
| `ACTIVATING` | User activation reserved; temporary claim may have been issued |
| `REGISTERED` | AWS Thing and operational certificate exist; no active owner |
| `CLAIMED` | Cognito user association committed |
| `RELEASE_PENDING` | Current owner released the device; cleanup/recommissioning pending |
| `REVOKED` | Device or certificate administratively disabled |
| `RETIRED` | Device permanently removed from service |

Connectivity (`ONLINE`/`OFFLINE`) is a separate operational property.

## 7. AWS Thing Rules

- One Thing represents one physical product serial.
- Use a unique X.509 certificate per physical device.
- Keep MQTT client ID equal to the Thing name.
- Use the Thing name and policy variables to scope device permissions.
- Do not rename a Thing. A replacement unit has a different serial and receives a new Thing.
- Normal owner transfer retains the existing Thing and healthy operational certificate. Ownership is changed in the application database.

### References

- [GS1 guidance on serialisation and unique identification](https://support.gs1.org/support/solutions/articles/43000734238-how-does-serialisation-differ-from-unique-identification-in-the-gs1-system-)
- [AWS CreateThing](https://docs.aws.amazon.com/iot/latest/apireference/API_CreateThing.html)
- [Create a Thing](https://docs.aws.amazon.com/iot/latest/developerguide/create-thing.html)
- [Thing policy variables](https://docs.aws.amazon.com/iot/latest/developerguide/thing-policy-variables.html)
