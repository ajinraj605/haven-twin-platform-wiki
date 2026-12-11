# Cloud Architecture Diagram

## 1. Service Architecture

```mermaid
flowchart TB
    subgraph Factory[Manufacturing]
        ST[Factory programming and test station]
        MFG[Manufacturing service API]
        CA[Manufacturing certificate authority]
        ST --> MFG
        MFG --> CA
    end

    subgraph Client[Customer environment]
        APP[Mobile application]
        COG[Amazon Cognito]
        DEV[RE5V1C firmware]
        LAN[Home router and local network]
        APP --> COG
        APP <-->|Local HTTPS via SoftAP IP or serial mDNS hostname| DEV
        DEV <-->|Wi-Fi| LAN
    end

    subgraph Backend[Cloud application backend]
        GW[API Gateway and JWT authorizer]
        API[Backend Lambda services]
        DB[(Application database including factory inventory)]
        KMS[AWS KMS grant-signing key]
        GW --> API
        API <--> DB
        API --> KMS
    end

    subgraph IoT[AWS IoT Core]
        CLAIM[CreateProvisioningClaim API]
        BROKER[MQTT data endpoint]
        TEMPLATE[Fleet Provisioning template]
        HOOK[Pre-provisioning Lambda hook]
        THING[Thing registry and certificates]
        SHADOW[Device Shadow]
        RULE[AWS IoT Rules]
        BROKER -->|Provisioning MQTT request| TEMPLATE
        TEMPLATE --> HOOK
        TEMPLATE --> THING
        BROKER <--> SHADOW
        BROKER --> RULE
    end

    MFG -->|Serial, MAC, model, TLS fingerprint, attestation public key and test result| DB
    CA -->|Per-device local HTTPS server certificate| ST
    ST -->|Flash firmware, serial and separate local keys| DEV
    APP -->|Cognito access token and API requests| GW
    APP -->|Discover HT_MODEL_SERIAL and join SoftAP| DEV
    DEV -->|Serial, MAC, model, firmware and attestation-key fingerprint over local TLS| APP
    API -->|CreateProvisioningClaim| CLAIM
    CLAIM -->|Temporary claim credentials| API
    HOOK -->|Validate serial, MAC, model, verified proof and reservation| DB
    API -->|Signed grant and temporary claim via HTTPS| APP
    APP -->|Wi-Fi and activation material via local TLS| DEV
    DEV -->|MQTT over TLS with temporary claim then operational certificate| BROKER
    RULE -->|Authenticated device events| API
    API -->|Authorized remote commands| BROKER
```

## 2. Main Network Paths

- **Provisioning:** Mobile app ↔ temporary device SoftAP using local HTTPS. App ↔ API Gateway over an internet path for authentication, eligibility and activation authorization.
- **Local control:** Mobile app ↔ device over the home LAN using its serial-derived mDNS hostname and local HTTPS certificate DNS SAN. This does not require internet or AWS IoT Core. mDNS and local-network permission behaviour are production validation items.
- **Remote control:** Mobile app ↔ API Gateway/backend ↔ AWS IoT Core MQTT ↔ device.
- **Device cloud:** Device ↔ AWS IoT Core using MQTT over TLS and its unique operational X.509 certificate.
- **Manufacturing:** Factory station ↔ manufacturing service ↔ application database and manufacturing CA. The database stores the serial-to-MAC mapping and local TLS certificate fingerprint.

The V1 SoftAP SSID is `HT_<MODEL>_<SERIAL>`. The permanent manufacturer serial is the only onboarding-related identifier printed on the enclosure for service traceability, but the customer never enters or scans it. The app discovers by model prefix, joins SoftAP, and reads the authoritative serial and MAC through the local HTTPS endpoint. The per-device local TLS certificate authenticates that endpoint; a separate device-attestation key signs a backend challenge. Neither serial, MAC nor SSID is an authentication factor.

## 3. AWS Resource Timing

| Resource | Created when |
|---|---|
| Serial and factory inventory record | Factory personalization and passing tests |
| Local HTTPS server certificate and device-attestation key | Factory personalization and inventory registration |
| Pending activation session | Authenticated user starts Add Device |
| Activation reservation | Backend validates device identity and available lifecycle status |
| Temporary Fleet Provisioning claim | Backend calls `CreateProvisioningClaim` after reservation and device proof |
| Permanent AWS IoT certificate | Device submits a CSR using the temporary claim |
| AWS IoT Thing | `RegisterThing` succeeds through the provisioning template |
| Device Shadow document | First accepted Shadow update |
| Customer ownership association | Backend finalizes after verifying Thing/certificate registration |

## 4. Services and Boundaries

| Service | Responsibility |
|---|---|
| Manufacturing station/service | Assign permanent serial, read station MAC, personalize firmware/identity, run tests and register factory inventory |
| Manufacturing CA | Issue per-device local HTTPS server certificates; implementation may use AWS Private CA or another approved CA |
| Amazon Cognito | User identity and token issuance |
| API Gateway | HTTPS API entry and JWT authorization |
| Backend Lambda/services | User/device authorization, activation sessions, atomic reservations, commands and event processing |
| Application DB | Factory inventory, serial-to-MAC mapping, activation sessions, ownership and settings |
| AWS KMS | Protect the backend activation-grant signing key |
| AWS IoT Core | Fleet Provisioning, Thing registry, X.509 authentication, MQTT and Device Shadow |
| Pre-provisioning Lambda | Validate serial, MAC, model, factory status and active reservation before provisioning |
| AWS IoT Rules | Route device events to backend event handlers |
| CloudWatch and CloudTrail | Operational monitoring and control-plane audit |

## 5. Scope

SQS is not required for synchronous activation, LAN control or relay command delivery. Introduce it only for a defined asynchronous workload that requires buffering and decoupling. Do not add services without an identified trigger, consumer and failure policy.

### References

- [AWS Fleet Provisioning](https://docs.aws.amazon.com/iot/latest/developerguide/provision-wo-cert.html)
- [AWS pre-provisioning hooks](https://docs.aws.amazon.com/iot/latest/developerguide/pre-provisioning-hook.html)
- [AWS IoT security best practices](https://docs.aws.amazon.com/iot/latest/developerguide/security-best-practices.html)
- [ESP8266 SoftAP configuration](https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/api-reference/wifi/esp_wifi.html)
