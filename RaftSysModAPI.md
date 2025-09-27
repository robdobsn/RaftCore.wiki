| URL | Verb| Description | e.g. req | e.g. resp |
|-|-|-|-|-|
| `subscription` | GET | Setup subscriptions to information published. The following pubished information is available (selected by the “name” field in the “pubRecs” array):
- “MultiStatus“ - information from the accelerometer, smart servos and general robot status
- “PowerStatus” - information from the Fuel-Gauge and power controller
- “AddOnStatus” - information about connected add-ons
To enable subscriptions for a specific type of information use the “rateHz” field to specify a non-zero publish rate in Hz.
To disable subscriptions specify a “rateHz” value of zero for the specific type of information.
Note that subscriptions operate “by channel” which means that subscriptions on a BLE connection can be different than on a WiFi connection.
Note that subscriptions on BLE and to the Micropython subsystem are turned on by default but all other subscriptions must be turned on for the specific channel. | subscription?action=update&name=Status&rateHz=10.0 | `{"req":"subscription?action=update&name=Status&rateHz=10.0","rslt":"ok"}` |
