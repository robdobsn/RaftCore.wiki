# StatePublisher Settings

| Setting  | Description  | Type  | Example  |
|-|-|-|-|
| `enable` | Enables or disables the state publisher functionality. | `bool` | `1` |
| `pubList` | A list of publications that define the state data to be published, along with triggers, rates, and interfaces. | `array` | |
| `name` | Name of the publication. | `string` | `"devjson"` |
| `trigger` | Trigger type that determines when the publication is sent (`Change`, `Time`, `TimeOrChange`). | `string` | `"Change"`, `"Time"`, `"TimeOrChange"` |
| `msgID` | The unique message ID used to identify this publication. | `string` | `"devjson"`, `"ScaderOpener"` |
| `rates` | A list of interfaces and protocols, along with the publication rate in Hz. | `array` | |
| `if` | The interface over which the publication is sent (e.g., `BLE`, `scaderOut`). | `string` | `"BLE"`, `"scaderOut"` |
| `protocol` | The protocol used for the publication (e.g., `RICSerial`, `RICFrame`, `RICJSON`). | `string` | `"RICSerial"`, `"RICJSON"` |
| `rateHz` | The rate at which the publication is sent (in Hz). | `float` | `10.0`, `1.0`, `0.1` |
