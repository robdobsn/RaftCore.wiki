# Raft System and SysManager Settings (including non-volatile values)

| Setting  | Description  | Type  | Default  | Example  |
|-|-|-|-|-|
| `SystemName`  | The name of the system. If not specified, a default name is used.  | string  | `"Unknown"` or project-defined  | N/A  |
| `SystemVersion`  | The version of the system. Used to track software versions.  | string  | `"0.0.0"`  | N/A  |
| `Manufacturer` | The manufacturer string - currently only reported via BLE System Information | string | | |
| `SysManager` | See SysManager Settings below | JSON object | |

## SysManager Settings

| Setting  | Description  | Type  | Default  | Example  |
|-|-|-|-|-|
| `DefaultName`  | A friendly name for the system if no other name has been set.  | string  | Same as `SystemName`  | `"HomeSystem"`  |
| `loopAllSysMods`  | Determines if all system modules should be looped over.  | boolean  | `true`  | N/A  |
| `loopSleepMs`  | The sleep time in milliseconds after each pass of the main loop over the system modules (0 for none).  | integer  | `1`  | `5`  |
| `supervisorEnable`  | Enables the supervisor to monitor system modules for performance issues (loop timing stats). If disabled, `reportSlowSysMod` is off too.  | boolean  | `true`  | N/A  |
| `slowSysModMs`  | Threshold in milliseconds for a module's `loop()` to be considered "slow". See [Slow SysMod reporting](RaftSysManager#slow-sysmod-reporting).  | integer  | `50`  | `100`  |
| `reportSlowSysMod`  | If enabled, reports modules that exceed the `slowSysModMs` threshold. In RaftCore versions after 1.58.1 the first slow loop of a module is logged at once and further slow loops are summarised every 10 seconds (count and maximum), noting how many slow file system writes (over 10 ms) occurred (flash erases, which stall all code running from flash), e.g. `loop sysMod MySysMod SLOW took 62ms (slow file system write)`. Totals since startup are in `sysmoddebug/SysMan` under `slow` (`n`, `maxMs`, `maxMod`, `fsSlowWrites`, `fsSlowWriteMs`).  | boolean  | `true`  | N/A  |
| `monitorPeriodMs`  | The interval in milliseconds at which system monitoring occurs.  | integer  | `10000`  | `5000`  |
| `reportEnable`  | Enables reporting of system status and statistics.  | boolean  | `true`  | N/A  |
| `reportList`  | A list of system modules to include in monitoring reports.  | array of strings  | `[]` (empty list)  | `["Module1", "Module2"]`  |
| `heapDetail`  | Adds a detailed heap and per-task stack breakdown to each periodic report. Can also be toggled at runtime with `sysman?heapDetail=1` (or `0`).  | boolean  | `false`  | `true`  |
| `rebootAfterNHours`  | Automatically reboots the system after a specified number of hours.  | integer  | `0` (disabled)  | `24`  |
| `rebootIfDiscMins`  | Reboots the system if it has been disconnected from the network for a specified number of minutes. Time while WiFi is stopped with NetMan `startMode` `onDemand` (and no Ethernet) doesn't count (RaftCore versions after 1.64.0).  | integer  | `0` (disabled)  | `60`  |
| `pauseWiFiforBLE`  | Pauses WiFi while there is a Bluetooth (BLE) session: a connected central that has sent a command (one that connects and sends nothing, such as the Windows Bluetooth stack refreshing its cache, doesn't pause it).  | boolean  | `false`  | `true`  |
| `serialNo`  | The system's serial number, stored in NVS.  | string  | `""` (empty string)  | `"1234-5678"`  |
| `altHwPrefix`  | An alternate prefix for hardware revision reporting.  | string  | `""` (empty string)  | `"RevA"`  |

## Non-volatile settings
| Setting  | Description  | Type  | Default  | Example  |
|-|-|-|-|-|
| `friendlyName`  | The system's friendly name, stored in NVS (Non-Volatile Storage).  | string  | `""` (empty string)  | `"HomeSystem"`  |
| `nameSet`  | A flag indicating if the friendly name has been manually set by the user (in non-volatile storage).  | boolean  | `false`  | `true`  |
