# BLE Configuration Parameters

| Setting               | Description                                                              | Type      | Default Value                | Example                |
|-----------------------|--------------------------------------------------------------------------|-----------|------------------------------|------------------------|
| `enable`              | Enables or disables BLE functionality.                                   | `bool`    | `false`                      | `true`                 |
| `maxPktLen`           | Maximum packet length for BLE communication.                             | `int`     | `500`                        | `250`                  |
| `outQSize`            | Size of the outbound message queue.                                       | `int`     | `30`                         | `20`                   |
| `mtuSize`             | Preferred MTU size for BLE communication. This can have a significant impact on throughput and should ideally be set at the max value which is 512 unless there is a good reason not to do so. | `int`     | `512`                        | `512`                  |
| `taskEnable`          | If `true`, a separate task is used for sending BLE messages. This doesn't seem to significantly improve performance so is normally not enabled.              | `bool`    | `false`                      | `true`                 |
| `taskCore`            | Core on which the BLE sending task runs.                                 | `int`     | `0`                          | `1`                    |
| `taskPriority`        | Priority of the BLE sending task.                                         | `int`     | `1`                          | `5`                    |
| `taskStack`           | Stack size of the BLE sending task.                                       | `int`     | `4000`                       | `8000`                 |
| `sendUseInd`          | Sends using indication instead of notification. This affects performance when sending from the device as Notifications are not acknowledged and Indications are. | `bool`    | `true`                       | `false`                |
| `minMsBetweenSends`   | Minimum time between sending outbound messages (in milliseconds). This can be used to avoid swamping the BLE connection and helps if high priority messages are being sent along with frequent low priority ones.| `int`     | `50`                         | `100`                  |
| `outMsgsInFlightMax`  | Maximum number of outbound messages in flight at a time.                  | `int`     | `10`                         | `5`                    |
| `llPacketTimePref`    | Preferred Link Layer packet time (in microseconds).                       | `int`     | `2500`                       | `3000`                 |
| `llPacketLengthPref`  | Preferred Link Layer packet length.                                       | `int`     | `251`                        | `128`                  |
| `advIntervalMs`| BLE advertising interval (in milliseconds). Selecting a longer advertising interval reduces power consumption which can be important when running on batteries. | `int`     | `0` (uses NimBLE default)           | `100`                  |
| `connIntvPrefMs`      | Preferred connection interval (in milliseconds). The minimum connection interval (7.5ms) maximises throughput but does not allow for light-sleep to occur so may not be ideal for battery powered devices. Longer intervals such as 50ms will reduce power consumption considerably but also reduce max throughput. This is a key balance parameter when tuning power consumption of low power devices. | `int`     | `15`                         | `20`                   |
| `connLatencyPref`     | Preferred connection latency.                                             | `int`     | `0`                          | `5`                    |
| `uuidCmdRespService`  | UUID for the command-response service.                                    | `string`  | Empty string                 | `"12345678-1234-5678-1234-567812345678"` |
| `uuidCmdRespCommand`  | UUID for the command characteristic.                                      | `string`  | Empty string                 | `"87654321-4321-8765-4321-876543218765"` |
| `uuidCmdRespResponse` | UUID for the response characteristic.                                     | `string`  | Empty string                 | `"abcdef12-3456-7890-abcd-ef1234567890"` |
| `stdServices`         | A list of standard BLE services to enable (e.g., Battery, Device Info).   | `array`   | `[]` (empty list)            | `["battery", "devInfo"]` |
