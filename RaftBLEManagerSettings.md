### BLE Configuration Parameters

### BLE Configuration Parameters

| Setting               | Description                                                              | Type      | Default Value                | Example                |
|-----------------------|--------------------------------------------------------------------------|-----------|------------------------------|------------------------|
| `enable`              | Enables or disables BLE functionality.                                   | `bool`    | `false`                      | `true`                 |
| `maxPktLen`           | Maximum packet length for BLE communication.                             | `int`     | `500`                        | `250`                  |
| `outQSize`            | Size of the outbound message queue.                                       | `int`     | `30`                         | `20`                   |
| `mtuSize`             | Preferred MTU size for BLE communication.                                | `int`     | `512`                        | `256`                  |
| `taskEnable`          | If `true`, a separate task is used for sending BLE messages.              | `bool`    | `false`                      | `true`                 |
| `taskCore`            | Core on which the BLE sending task runs.                                 | `int`     | `0`                          | `1`                    |
| `taskPriority`        | Priority of the BLE sending task.                                         | `int`     | `1`                          | `5`                    |
| `taskStack`           | Stack size of the BLE sending task.                                       | `int`     | `4000`                       | `8000`                 |
| `sendUseInd`          | Sends using indication instead of notification.                          | `bool`    | `true`                       | `false`                |
| `minMsBetweenSends`   | Minimum time between sending outbound messages (in milliseconds).         | `int`     | `50`                         | `100`                  |
| `outMsgsInFlightMax`  | Maximum number of outbound messages in flight at a time.                  | `int`     | `10`                         | `5`                    |
| `llPacketTimePref`    | Preferred Link Layer packet time (in microseconds).                       | `int`     | `2500`                       | `3000`                 |
| `llPacketLengthPref`  | Preferred Link Layer packet length.                                       | `int`     | `251`                        | `128`                  |
| `advIntervalMs`       | BLE advertising interval (in milliseconds).                              | `int`     | `0` (uses NimBLE default)           | `100`                  |
| `connIntvPrefMs`      | Preferred connection interval (in milliseconds).                         | `int`     | `15`                         | `20`                   |
| `connLatencyPref`     | Preferred connection latency.                                             | `int`     | `0`                          | `5`                    |
| `uuidCmdRespService`  | UUID for the command-response service.                                    | `string`  | Empty string                 | `"12345678-1234-5678-1234-567812345678"` |
| `uuidCmdRespCommand`  | UUID for the command characteristic.                                      | `string`  | Empty string                 | `"87654321-4321-8765-4321-876543218765"` |
| `uuidCmdRespResponse` | UUID for the response characteristic.                                     | `string`  | Empty string                 | `"abcdef12-3456-7890-abcd-ef1234567890"` |
| `stdServices`         | A list of standard BLE services to enable (e.g., Battery, Device Info).   | `array`   | `[]` (empty list)            | `["battery", "devInfo"]` |
