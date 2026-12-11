# Application Database

The application database stores platform records, not authentication secrets or device private keys.

## Responsibility

| Data | Primary system |
|---|---|
| User sign-in and authentication | Amazon Cognito |
| Product serial, MAC mapping and factory tests | Application factory inventory |
| AWS Thing/certificate association cache | Application DB, verified against AWS IoT |
| User-device ownership and roles | Application DB, keyed by Cognito `sub` and `serialNumber` |
| Customer names, locations and schedules | Application DB |
| Live desired/reported device state | AWS IoT Device Shadow; optional read cache in DB |

## Data Model

See [Database Data Model](Database-Data-Model) for the detailed fields, keys, constraints, lifecycle transactions and retention rules.

## Core Rules

- `serialNumber` is the primary product identifier.
- `macAddress` is a unique secondary hardware attribute.
- `thingName` is `HT_<MODEL>_<SERIAL>` and remains stable across ownership transfer.
- `cognitoSub` comes only from a backend-validated Cognito access token.
- Enforce one active owner per serial in V1.
- Do not persist local or AWS device private keys, temporary provisioning claims, customer Wi-Fi passwords or user passwords.
- Database engine remains undecided until transactional requirements and deployment constraints are reviewed.
