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
}
```

**Notes:** 
- DeviceManager automatically scans the I2C bus to detect devices. For details on the scanning process, priority lists, and multiplexer handling, see [I2C Device Scanning](I2CDeviceScanning).
- DeviceManager automatically publishes device data through the `devjson` and `devbin` topics. For details on the published message formats and how to subscribe to device data, see [Device Data Publishing](DeviceDataPublishing).

## `Buses`

Array of configurations for Buses which must contain at least the settings defined below. Any other information is passed to the bus constructor as part of the JSON configuration and is specific to the type of bus being defined.

| Setting | Description | Type | Default  | Example |
|-|-|-|-|-|
| `name` | The name of the bus.| string | N/A | `"I2CA"`|
| `type` | The type of the bus which must match a registered bus type | string  | N/A | `"I2C"` |

## `Devices`

An array of configurations for Devices which must contain at least the settings defined below. Any other information is passed to the device constructor as part of the JSON configuration and is specific to the type of device being defined.

| Setting | Description | Type | Default  | Example |
|-|-|-|-|-|
| `name` | The name of the device.| string | N/A | `"Buzzer1"`|
| `class` | The class name of the device which must match a registered device class | string  | N/A | `"Buzzer"` |
| `enable` | true (or non-zero) if the device is to be created. | string (optional) | `false` | `true`|


