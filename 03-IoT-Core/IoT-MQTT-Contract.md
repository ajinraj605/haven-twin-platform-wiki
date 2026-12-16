# MQTT Topics and Payloads

## 1. MQTT Identity

- MQTT client ID must equal the AWS IoT Thing name.
- Thing name format: `HT_<MODEL>_<SERIAL>`.
- `serialNumber` is the permanent product identifier. `macAddress` is a secondary Wi-Fi interface attribute.
- Each physical device authenticates with its own operational X.509 certificate over MQTT/TLS.

## 2. Topic Convention

Use a per-Thing topic namespace:

| Topic | Direction | QoS | Retained | Purpose |
|---|---|---:|---|---|
| `haven/v1/devices/{thingName}/commands` | Cloud → Device | 1 | No | One-shot relay commands |
| `haven/v1/devices/{thingName}/events` | Device → Cloud | 1 | No | Command acknowledgements and lifecycle events |
| `haven/v1/devices/{thingName}/configuration` | Cloud → Device | 1 | No | Versioned schedule/configuration snapshot |
| `haven/v1/devices/{thingName}/status` | Device → Cloud | 1 | No | Status snapshot and diagnostics |

AWS reserved Shadow topics are used for Shadow operations. Do not duplicate Shadow semantics on custom topics.

## 3. Command Payloads

### Relay Set

```json
{
  "commandId": "0e8c4c5e-58a6-4e90-a5a0-6a8b65e194e5",
  "type": "relay.set",
  "requestedState": "ON",
  "issuedAt": "2026-11-24T08:00:00Z"
}
```

### Inching

```json
{
  "commandId": "2c43db8e-126b-4f1e-b69f-01d7d65a9a93",
  "type": "relay.inch",
  "durationMs": 1000,
  "issuedAt": "2026-11-24T08:01:00Z"
}
```

`durationMs` must pass firmware-defined bounds. Device rejects unsupported values and reports failure. It also rejects a command that does not match its configured operating mode (`relay.set` in `INCHING`, `relay.inch` in `ON_OFF`) and reports failure.

## 4. Event Payload

```json
{
  "eventId": "f90b3dd4-7021-4c8d-8f3b-3d6d6b1e7e0e",
  "type": "command.completed",
  "serialNumber": "7K4M2Q8V9P3D6X1Z",
  "commandId": "0e8c4c5e-58a6-4e90-a5a0-6a8b65e194e5",
  "result": "SUCCESS",
  "relayState": "ON",
  "stateRevision": 43,
  "reportedAt": "2026-11-24T08:00:01Z"
}
```

QoS 1 can redeliver. Firmware/backend deduplicate by event/command ID. An already completed inching pulse must not be repeated.

## 5. Ownership Events

### Device Released

```json
{
  "eventId": "f4a8ae5a-9d65-44c7-8bb6-3b3380b33b40",
  "type": "device.released",
  "releaseId": "8d1e7501-4d22-48e2-98b7-e3b571f9c8f5",
  "serialNumber": "7K4M2Q8V9P3D6X1Z",
  "reportedAt": "2026-11-25T08:00:00Z"
}
```

### Device Recommissioned

```json
{
  "eventId": "d28f9b8f-2c68-45b0-bf84-85a2e31e14d5",
  "type": "device.recommissioned",
  "activationId": "2ecf9c23-2e04-4fc0-b08c-f88b5c16995d",
  "serialNumber": "7K4M2Q8V9P3D6X1Z",
  "configurationRevision": 1,
  "reportedAt": "2026-11-25T08:00:00Z"
}
```

Backend validates the Thing/certificate association, topic namespace and expected release/recommission session. Payload serial alone is not trusted.

## 6. Versioned Configuration

Application DB is the source of truth for schedules. Backend increments `scheduleVersion`, updates the desired configuration and publishes a versioned snapshot. Device validates, persists and reports the applied version. Older configuration revisions are rejected.

```json
{
  "configurationVersion": 12,
  "timeZone": "Asia/Kolkata",
  "schedules": [
    {
      "scheduleId": "morning-on",
      "enabled": true,
      "daysOfWeek": [1, 2, 3, 4, 5],
      "localTime": "07:00",
      "operation": {"type": "relay.set", "state": "ON"}
    }
  ]
}
```

## 7. Status Payload

```json
{
  "serialNumber": "7K4M2Q8V9P3D6X1Z",
  "firmwareVersion": "1.0.0",
  "relayState": "OFF",
  "stateRevision": 44,
  "reportedAt": "2026-11-24T08:05:00Z"
}
```

## 8. Device Policy Scope

Each device policy allows connect only with its Thing name as client ID and access only to that device's commands, events, status, configuration and Shadow resources. Do not grant fleet-wide wildcard permissions. See [Cloud Security and Authentication](Cloud-Security-and-Authentication).
