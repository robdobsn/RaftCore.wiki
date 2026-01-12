# StatePublisher Settings

| Setting  | Description  | Type  | Example  |
|-|-|-|-|
| `enable` | Enables or disables the state publisher functionality. | `bool` | `1` |
| `pubList` | A PubRecord list that define the state data to be published | `array` | |

Each PubRecord is as follows:

| Setting  | Description  | Type  | Example  |
|-|-|-|-|
| `topic` | Topic name for the publication record | `string` | `"devjson"` |
| `trigger` | Trigger type that determines when the publication is sent (`change`, `time`, `timeorchange`). Default is `timeorchange`. Note: Publishing now requires subscription via API for ALL interfaces (including BLE and serial). | `string` | `"change"`, `"time"`, `"timeorchange"` |

## Subscription Parameters

Subscriptions are now required for all interfaces. When subscribing via the `/subscription` REST API, the following parameters are supported:

| Parameter  | Description  | Type  | Example  |
|-|-|-|-|
| `topic` | Topic name to subscribe to (must match a topic in pubList) | `string` | `"devjson"` |
| `rateHz` | The rate at which the publication is sent (in Hz). Use 0 to disable. | `float` | `10.0`, `1.0`, `0.1` |
| `trigger` | Override the trigger type defined in config (optional) | `string` | `"change"`, `"time"`, `"timeorchange"` |
| `minTimeBetweenMs` | Minimum time between messages in milliseconds (optional) | `integer` | `100`, `50`, `1000` |

## Example JSON

```json
"Publish": {
    "enable": 1,
    "pubList": [
        {
            "topic": "MyStatus",
            "trigger": "timeorchange"
        }
    ]
}
```

## Example Subscription Request

After configuration, clients must subscribe to topics via the REST API:

```json
{
    "action": "update",
    "pubRecs": [
        {
            "topic": "MyStatus",
            "rateHz": 10.0,
            "trigger": "timeorchange",
            "minTimeBetweenMs": 100
        }
    ]
}
```