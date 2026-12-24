# AWS IoT Device Shadow

The associated Thing name is `HT_<MODEL>_<SERIAL>`. Permanent product identity (`serialNumber`) and hardware interface identity (`macAddress`) are static registry/factory metadata. Dynamic firmware version, connectivity and relay output belong in reported state.

## 1. Purpose

The Device Shadow stores the latest durable desired configuration and the latest device-reported state. It is not a command queue and should not be used to retain momentary relay actions.

## 2. V1 Shadow Schema

### Desired State

Desired values are persistent configuration requested by the application/backend.

| Field | Type | Example | Meaning |
|---|---|---|---|
| `configuration.operatingMode` | string | `ON_OFF` | `ON_OFF` or `INCHING` |
| `configuration.schedulingEnabled` | boolean | `true` | Whether schedules may run; applies only in `ON_OFF` mode |
| `configuration.inchingDefaultMs` | integer | `1000` | Default duration for a user-requested inching action |
| `configuration.scheduleVersion` | integer | `12` | Latest schedule revision requested by the backend |
| `configuration.timeZone` | string | `Asia/Kolkata` | Time-zone identifier used when interpreting local schedules |

The backend remains the source of truth for schedule definitions. When `scheduleVersion` changes, the backend sends the full versioned schedule snapshot on the MQTT configuration topic defined in [MQTT Contract](IoT-MQTT-Contract). The device stores the latest valid snapshot locally for offline execution and reports the applied version.

### Reported State

| Field | Type | Example | Meaning |
|---|---|---|---|
| `relayState` | string | `ON` | Actual electrical relay output state |
| `firmwareVersion` | string | `1.0.0` | Firmware currently running |
| `stateRevision` | integer | `42` | Device-local monotonically increasing state revision |
| `configuration.operatingMode` | string | `ON_OFF` | Operating mode applied by firmware |
| `configuration.schedulingEnabled` | boolean | `true` | Scheduling setting applied by firmware |
| `configuration.inchingDefaultMs` | integer | `1000` | Default inching duration applied by firmware |
| `configuration.scheduleVersion` | integer | `12` | Schedule revision successfully stored by firmware |
| `lastStateChangeAt` | ISO-8601 UTC timestamp | `2026-11-24T08:00:00Z` | Latest relay state change timestamp, when time is valid |
| `lastBootAt` | ISO-8601 UTC timestamp | `2026-11-24T07:55:00Z` | Latest boot time, when synchronized time is valid |

An online/offline value reported in Shadow is only the last reported observation and can become stale after an unexpected disconnect. Backend online status should use AWS IoT lifecycle/disconnect events and a last-seen timeout; do not treat a stale Shadow field as real-time connectivity.

The Shadow is the system of record for these settings and reported values. The application database does not mirror them; the backend reads the Shadow when the app needs them (see [Database Design](Database-Design)). When a device changes owner, the backend resets the customer-specific `desired` configuration.

## 3. Example Document

```json
{
  "state": {
    "desired": {
      "configuration": {
        "operatingMode": "ON_OFF",
        "schedulingEnabled": true,
        "inchingDefaultMs": 1000,
        "scheduleVersion": 12,
        "timeZone": "Asia/Kolkata"
      }
    },
    "reported": {
      "relayState": "OFF",
      "firmwareVersion": "1.0.0",
      "stateRevision": 42,
      "configuration": {
        "operatingMode": "ON_OFF",
        "schedulingEnabled": true,
        "inchingDefaultMs": 1000,
        "scheduleVersion": 12
      },
      "lastStateChangeAt": "2026-11-24T08:00:00Z"
    }
  }
}
```

This is the V1 logical contract; implementation must validate AWS Shadow document size and firmware memory limits.

## 4. Command vs Shadow Rule

- `relay.set` and `relay.inch` are one-shot operations sent as MQTT command messages.
- Durable configuration such as default inching duration is represented in `desired` and acknowledged by `reported` after applying it.
- The device reports `relayState` after any command or local action.
- Never retain `desired.relayState` as a pending command. A retained old relay target could undo a newer LAN operation after a cloud outage.

## 5. Offline Synchronization

1. LAN operation updates the actual relay and local `stateRevision` immediately.
2. Device continues without internet and stores the latest reported values locally.
3. On AWS reconnect, the device publishes its current reported state and Shadow update.
4. Configuration deltas are processed by version; the device downloads/applies the versioned schedule snapshot and reports the applied `scheduleVersion`. Stale versions are ignored.
5. Commands are not retained. An MQTT command is accepted only while the device is connected, acknowledged by `commandId` and processed idempotently.

Static hardware identity (`serialNumber`, `macAddress`, model and revision) belongs in Thing attributes, not duplicated in the Shadow. The device's relay output is authoritative for actual state. Relay state is not physical gate-position feedback.
