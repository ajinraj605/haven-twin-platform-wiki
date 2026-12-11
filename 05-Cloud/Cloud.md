# Cloud

This section documents the cloud architecture and complete service flow for the Smart Device Management Platform.

## Cloud Deliverables

| Task | Document | Coverage |
|---|---|---|
| 12. Cloud architecture diagram | [Cloud Architecture Diagram](Cloud-Architecture-Diagram) | AWS services, application components, trust boundaries and network paths |
| 13. Complete cloud flow | [Cloud End-to-End Flow](Cloud-End-to-End-Flow) | Manufacturing, discovery, activation, AWS registration, normal operation, state sync, transfer and recovery |
| AWS device provisioning | [Cloud Device Provisioning](Cloud-Device-Provisioning) | Fleet Provisioning template, roles, claim, CSR and hook |
| 14. Security and authentication | [Cloud Security and Authentication](Cloud-Security-and-Authentication) | Cognito login/tokens, device identity, challenge proof, IoT policies, IAM, RBAC, encryption and audit |

## V1 Service Baseline

| Service | Responsibility |
|---|---|
| Amazon Cognito | User accounts, authentication and tokens |
| API Gateway | HTTPS API entry and JWT/Cognito authorization |
| AWS Lambda/backend services | Business logic, activation, commands and event processing |
| Application DB | Factory inventory, serial mapping, activation sessions, ownership and settings |
| AWS KMS | Backend activation-grant signing key protection |
| AWS IoT Core | Fleet Provisioning, Thing registry, certificates, MQTT and Device Shadow |
| Manufacturing CA | Per-device local HTTPS server certificate issuance; factory inventory stores separate attestation public keys |
| CloudWatch / CloudTrail | Operational monitoring and control-plane audit |

SQS is not required for synchronous onboarding or relay command delivery. Add it only for a defined asynchronous workload.

## Resource Creation Boundary

Factory creates serial and inventory records. The per-device AWS Thing is created only when `RegisterThing` succeeds during first customer activation. The device Shadow document is initialized by its first accepted update.
