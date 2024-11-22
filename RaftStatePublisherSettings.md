# StatePublisher Settings

| Setting  | Description  | Type  | Example  |
|-|-|-|-|
| `enable` | Enables or disables the state publisher functionality. | `bool` | `1` |
| `pubList` | A PubRecord list that define the state data to be published | `array` | |

Each PubRecord is as follows:

| Setting  | Description  | Type  | Example  |
|-|-|-|-|
| `topic` | Topic name for the publication record | `string` | `"devjson"` |
| `trigger` | Trigger type that determines when the publication is sent (`change`, `time`, `timeorchange`). | `string` | `"change"`, `"time"`, `"timeorchange"` |
| `minStateChangeMs` | Minimum time in ms between publishes when state-change is monitored | `100` | `50` |
| `ifs` | A PubInterfaceRecord list which defines pre-subscribed interfaces so that publication on those interfaces occurrs without the need to subscribe. Note that interfaces may also subscribe to topics using the REST API. | `array` | |

Each PubInterfaceRecord is as follows:

| Setting  | Description  | Type  | Example  |
|-|-|-|-|
| `if` | The interface over which the publication is sent (e.g., `BLE`, `scaderOut`). | `string` | `"BLE"`, `"scaderOut"` |
| `protocol` | The protocol used for the publication (e.g., `RICSerial`, `RICFrame`, `RICJSON`). | `string` | `"RICSerial"`, `"RICJSON"` |
| `rateHz` | The rate at which the publication is sent (in Hz). | `float` | `10.0`, `1.0`, `0.1` |

## Example JSON

```json
"Publish": {
    "enable": 1,
    "pubList": [
        {
            "topic": "MyStatus",
            "trigger": "timeorchange",
            "rates": [
                {
                    "if": "ws",
                    "protocol": "RICJSON",
                    "rateHz": 0.1
                },
                                {
                    "if": "BLE",
                    "protocol": "RICJSON",
                    "rateHz": 10.0
                }
            ]
        }
    ]
}
```