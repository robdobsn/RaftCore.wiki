# Raft DeviceManager Settings

```json
{
    "Buses": [
        BusConfig#1,
        BusConfig#2
    ],
    "Devices": [
        DeviceConfig#1,
        DeviceConfig#2
    ],
    "typeTable": {
        "maxExtendedRecords": 32,
        "maxExtendedBytes": 20480
    }
}
```

**Notes:** 
- DeviceManager automatically scans the I2C bus to detect devices. For details on the scanning process, priority lists, and multiplexer handling, see [I2C Device Scanning](I2CDeviceScanning).
- DeviceManager automatically publishes device data through the `devjson` and `devbin` topics. For details on the published message formats and how to subscribe to device data, see [Device Data Publishing](DeviceDataPublishing).

## `typeTable`

Limits for device type records added at runtime (extended records - e.g. the records of static devices). Base records are compiled into the firmware and stored in flash, so they need no limit. Each extended record is one allocation, in PSRAM when the board has it (a typical record is about 540 bytes).

| Setting | Description | Type | Default | Example |
|-|-|-|-|-|
| `maxExtendedRecords` | Most extended records | int | 256 with PSRAM, 32 without | `64` |
| `maxExtendedBytes` | Most bytes used by extended records | int | 262144 with PSRAM, 20480 without | `40000` |

A record that would exceed either limit is not added: a static device whose record isn't added has no device type, and an error is logged. A static device whose record has the same key (`type`) as one already added but different content (for example a different data size) is also not added - give it a distinct `type`.

## `typePolicy`

Sets whether device type records are used for identification, by device type key. Only identification is affected: `typeinfo`, decoding and subscriptions are the same whatever the policy.

| Policy | Meaning |
|-|-|
| `enabled` | Used for identification (the default) |
| `disabled` | Not used: the next record that can identify a device at that address gets the chance, then any identification hook |
| `disabledClaim` | Not used, but the address still counts as claimed: it stays reserved (re-addressable devices keep off it) and identification hooks aren't run there |

```json
"typePolicy": { "VCNL4040": "disabled", "AS5600": "disabledClaim" }
```

A protected type (see `expectType`) can't be disabled. A policy applies to devices identified after it is set; a device already identified keeps its type until it is identified again. A compiled catalogue can also set a record's initial policy with `"disable": true` or `"disable": "claim"` - see [Device Type Record Format](DeviceTypeRecordFormat).

## `Buses`

Array of configurations for Buses which must contain at least the settings defined below. Any other information is passed to the bus constructor as part of the JSON configuration and is specific to the type of bus being defined.

| Setting | Description | Type | Default  | Example |
|-|-|-|-|-|
| `name` | The name of the bus.| string | N/A | `"I2CA"`|
| `type` | The type of the bus which must match a registered bus type | string  | N/A | `"I2C"` |

## `Devices`

An array of configurations for Devices. Each entry is either a **static-device entry** (identified by the presence of a `class` field — DeviceManager instantiates the device via the DeviceFactory) or a **bus-tagging entry** (no `class` field — used purely to assign a friendly `name` and/or `role` to a bus-discovered device identified by its `bus`+`addr`).

### Static-device entries

A `class` field is required. Any other information is passed to the device constructor as part of the JSON configuration and is specific to the type of device being defined.

| Setting | Description | Type | Default  | Example |
|-|-|-|-|-|
| `class` | The class name of the device which must match a registered device class. | string  | N/A | `"Buzzer"` |
| `name` | Optional friendly name for the device. Recorded in DeviceManager's name map and returned by `/devman/typeinfo` and `/devman/listdevs`. | string (optional) | — | `"Buzzer1"` |
| `role` | Optional role tag. The default role is `normal`; set to `system` to mark the device as system infrastructure (e.g. fuel gauge, RTC) so that consumers can distinguish it from standard measurement devices. | string (optional) | `"normal"` | `"system"` |
| `enable` | `true` (or non-zero) if the device is to be created. | bool (optional) | `true` | `false` |

### Bus-tagging entries

Used to attach a friendly `name` and/or `role` to a device that is dynamically detected on a bus (i.e. not instantiated from the `Devices` list). No factory instantiation occurs — the entry exists purely to associate metadata with the bus address.

| Setting | Description | Type | Default  | Example |
|-|-|-|-|-|
| `bus` | Bus name (e.g. `"I2CA"`) on which the device lives. | string | N/A | `"I2CA"` |
| `addr` | Device address on the bus (hex, with or without `0x`). | string | N/A | `"0x36"` |
| `name` | Friendly name to assign to the bus device. | string (optional) | — | `"FuelGauge"` |
| `role` | Role tag for the bus device (e.g. `"system"`). | string (optional) | `"normal"` | `"system"` |
| `expectType` | With `role: "system"`: the device type key this device must be. That type is protected - it can't be disabled, overridden or replaced (by `typePolicy`, a type file or code). A device at this address identified as a different type is logged as an error, and code that uses the device can check the expected type (`DeviceManager::getDeviceExpectedType()`) so it doesn't misread its data. | string (optional) | — | `"MAX17048"` |
| `enable` | Set to `false` to skip this entry. | bool (optional) | `true` | `false` |

### Example

```json
"Devices": [
    { "class": "Buzzer", "name": "Buzzer1" },
    { "class": "MotorControl", "name": "MotorControl", "role": "system" },
    { "bus": "I2CA", "addr": "0x36", "name": "FuelGauge", "role": "system", "expectType": "MAX17048" },
    { "bus": "I2CA", "addr": "0x6a", "name": "IMU1" }
]
```

> The `role` and `name` mappings configured here can also be changed at runtime through the [`/devman/setname`](DeviceManagerRESTAPI#8-devmansetname) and [`/devman/setrole`](DeviceManagerRESTAPI#9-devmansetrole) REST endpoints (in-memory only — runtime changes are not persisted).


