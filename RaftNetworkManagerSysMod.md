# NetworkManager SysMod

## Overview
The Network Manager module is responsible for managing the network state, including WiFi and Ethernet configuration, retries, and connection monitoring. It provides APIs to configure WiFi in both STA (Station) and AP (Access Point) modes, manage Ethernet settings, and monitor network status. WiFi can be started at setup or on demand, with fast reconnect to the last access point and a per-device static IP for devices which must connect quickly (e.g. on waking from deep sleep - see [Network Manager Settings](RaftNetworkManagerSettings#wifi-started-on-demand-startmode)). It also provides WiFi link diagnostics and recovers a link which has stopped passing data (see [`wifidiag`](#wifidiag-wifi-diagnostics-recovery-and-link-options) and [WiFi Link Troubleshooting](WiFiLinkTroubleshooting)).

## NetworkManager Settings
When constructed normally (in RaftCoreApp for instance) the NetworkManager is configured using the contents of the SysTypes key `NetMan`. The settings available to configure Network are described in [Network Manager Settings](RaftNetworkManagerSettings)

---

## Constructor

### `NetworkManager::NetworkManager`
- **Parameters**:
  - `pModuleName`: The name of the network module.
  - `sysConfig`: The system configuration object.

Initializes the Network Manager with the given module name and system configuration. It also sets the module as a singleton instance.

---

## Setup

### `NetworkManager::setup`
Sets up the network based on the provided configuration, including enabling WiFi STA and AP modes, setting SSID and password, and configuring the hostname.

- **Steps**:
  - Retrieves the network settings from the system configuration.
  - Applies a static IP set for this device with [`wifiip`](#wifiip-static-ip-for-this-device) (kept in NVS), which overrides the SysType's `wifiStatic...` settings. The setting is read again each time NetMan starts WiFi later (e.g. `wifistart`, or `w` while WiFi is stopped).
  - Sets the hostname based on the system's friendly name (if available).
  - Configures the network (WiFi STA/AP modes and Ethernet). WiFi is started here unless `startMode` is `onDemand`.
  - Logs the network configuration.
  - If WiFi is started, configures WiFi STA and AP SSID and passwords from the settings (`wifiSSID`, `wifiPW`, `wifiAPSSID`, `wifiAPPW`). With `startMode` `onDemand` this is done each time WiFi starts. STA credentials are only reconfigured if they differ from the stored ones, as reconfiguring causes a disconnect and reconnect and forgets the fast reconnect access point.

---

## Starting WiFi on demand

With `"startMode": "onDemand"` in the `NetMan` settings WiFi isn't started at setup (see [WiFi started on demand](RaftNetworkManagerSettings#wifi-started-on-demand-startmode)). It is started and stopped with:

- a JSON command from another SysMod (`receiveCmdJSON`), e.g. `sysModSendCmdJSON("NetMan", R"({"cmd":"wifiStart","fullScan":0})")` or `{"cmd":"wifiStop"}`. `wifiStart` returns `RAFT_INVALID_OPERATION` if WiFi couldn't be started (e.g. neither `wifiSTAEn` nor `wifiAPEn` is set);
- the [`wifistart` and `wifistop`](#wifistart-and-wifistop-start-and-stop-wifi) API.

`fullScan` 1 forgets the [fast reconnect](RaftNetworkManagerSettings#fast-reconnect-wifistafastreconnect) access point for this start and scans all channels for the strongest. The `w`, `wap` and `wc` APIs start WiFi first if it is stopped. (RaftCore versions after 1.64.0, RaftSysMods after 1.29.0)

For a low-power mode, `{"cmd":"lowPower","enable":1}` stops WiFi if it's running, and `{"cmd":"lowPower","enable":0}` starts it again only if that command stopped it, so on-demand WiFi that wasn't running stays off. See [commands sent to all SysMods](SysMods#commands-sent-to-all-sysmods) (RaftSysMods after 1.30.0). Starting it again has not been run on hardware yet.

---

## Loop

### `NetworkManager::loop`
The loop function is called frequently to service the network system and monitor changes in connection status. It triggers registered callbacks on status changes.

- **Functionality**:
  - Services the network system.
  - Checks for changes in connection status (whether an IP address is assigned).
  - Notifies registered callbacks if the status changes.

---

## API Endpoints

The `NetworkManager` exposes several REST API endpoints to control network settings. These include configuring WiFi, scanning for networks, and managing WiFi credentials.

### API List

The API for NetworkManager is included in the [Raft API List](RaftFullAPIList)

| Endpoint     | Method | Description                                                 |
|--------------|--------|-------------------------------------------------------------|
| `/w`         | GET    | Setup WiFi in STA mode, e.g., `/w/SSID/password`.            |
| `/wap`       | GET    | Setup WiFi in AP mode, e.g., `/wap/SSID/password`.           |
| `/wc`        | GET    | Clear WiFi settings.                                         |
| `/wifipause` | GET    | Pause or resume WiFi, e.g., `/wifipause/pause`, `/wifipause/resume`. |
| `/wifiscan`  | GET    | Scan for WiFi networks: `/wifiscan/start` starts a scan, `/wifiscan/results` returns scan status (in progress / done / failed) and cached results. |
| `/wifidiag`  | GET    | WiFi link diagnostics. With parameters, sets link options (power save, TX power, protocol, bandwidth, gateway ping and recovery, AP lock). (RaftCore versions after 1.58.1) |
| `/wifistart` | GET    | Start WiFi (e.g. when `startMode` is `onDemand`), `/wifistart?fullScan=1` scans all channels for the strongest access point. (RaftSysMods versions after 1.29.0) |
| `/wifistop`  | GET    | Stop WiFi. (RaftSysMods versions after 1.29.0) |
| `/wifiip`    | GET    | Static IP for this device, used from the next WiFi start (`wifistop` then `wifistart`, or a restart), e.g. `/wifiip/192.168.1.30/192.168.1.1`, `/wifiip/clear`, `/wifiip` to show it. (RaftSysMods versions after 1.29.0) |

## API Details

### `/w` (WiFi STA Setup)

- **Description**: Configures the WiFi STA mode by setting the SSID and password. WiFi is started first if it is stopped (`startMode` `onDemand`). The credentials are always reconfigured (a disconnect and reconnect), even if unchanged, and any [fast reconnect](RaftNetworkManagerSettings#fast-reconnect-wifistafastreconnect) access point is forgotten.
- **Method**: GET
- **URL Parameters**:
  - SSID: The WiFi SSID.
  - Password: The WiFi password.
- **Example**: `/w/SSID/password`
- **Response**: JSON with success or failure of configuration.

### `/wap` (WiFi AP Setup)

- **Description**: Configures the WiFi AP mode by setting the SSID and password. WiFi is started first if it is stopped (`startMode` `onDemand`).
- **Method**: GET
- **URL Parameters**:
  - SSID: The WiFi AP SSID.
  - Password: The WiFi AP password.
- **Example**: `/wap/SSID/password`
- **Response**: JSON with success or failure of configuration.

### `/wc` (WiFi Clear)

- **Description**: Clears the stored WiFi credentials and optionally restarts the system. WiFi is started first if it is stopped (`startMode` `onDemand`), as it must be started to clear them.
- **Method**: GET
- **URL Parameters**: Optionally, `norestart` to avoid restarting the system.
- **Example**: `/wc/norestart`
- **Response**: JSON with success or failure of the WiFi clear operation.

### `/wifipause` (WiFi Pause/Resume)

- **Description**: Pauses or resumes WiFi operations.
- **Method**: GET
- **URL Parameters**: 
  - `pause` to pause WiFi.
  - `resume` to resume WiFi.
  - any other value (e.g. `status`) reports whether WiFi is paused without changing it.
- **Example**: `/wifipause/pause`
- **Response**: JSON with the WiFi pause status, e.g. `{"req":"wifipause/status","isPaused":1,"rslt":"ok"}`.

### `/wifiscan` (WiFi Scan)

- **Description**: Scans for available WiFi access points. The scan runs asynchronously: `start` kicks it off and returns immediately, and `results` is polled to find out when it has finished and to get the list of access points.
- **Method**: GET
- **URL Parameters**: 
  - `start` to start scanning. Returns the scan status.
  - `results` to get the scan status and the cached results of the last completed scan.
- **Example**: `/wifiscan/start`
- **Response**: JSON with a `scan` status object and (for `results`) a `wifi` list of access points.

> The behaviour described here applies to RaftCore versions after 1.54.1. Earlier firmware behaves differently - see [Older firmware](#older-firmware-raftcore-1541-and-earlier) below. Clients that need to work with both should follow [Client polling guidance](#client-polling-guidance).

#### `wifiscan/start`

Starts a new scan and returns the scan status:

```json
{"req":"wifiscan/start","scan":{"state":"scanning","id":1,"elapsedMs":0},"rslt":"ok"}
```

- A `start` request while a scan is already in progress is not an error - the scan is not restarted and the status of the running scan is returned (`id` is unchanged).
- A `start` request within 1 second of a scan completing does not start a new scan either - the status of the just-completed scan is returned (`state` is `done`, `id` is unchanged and `ageMs` is small) and its results are fresh. This protects against repeated `start` requests which were queued while the link was unresponsive during the scan (see [Client polling guidance](#client-polling-guidance)).
- `rslt` is `fail` only if the scan could not be started. The `scan` object is still returned, with `state` of `failed` and the reason in `err`:

```json
{"req":"wifiscan/start","scan":{"state":"failed","id":2,"durMs":0,"ageMs":0,"err":"busy (STA connecting)","count":7,"found":7,"new":0,"lost":0},"rslt":"fail"}
```

The most common reason is `busy (STA connecting)`: the ESP-IDF WiFi driver rejects a scan while a station connection attempt is in progress (which happens repeatedly if the configured SSID is not reachable). The client can simply retry the `start` a short time later.

#### `wifiscan/results`

Returns the scan status and the cached results of the last completed scan. `rslt` is always `ok` - the `scan.state` value indicates whether a scan is in progress, done or failed.

While a scan is in progress (the `wifi` list holds the results of the *previous* completed scan, or is empty if there hasn't been one):

```json
{"req":"wifiscan/results","scan":{"state":"scanning","id":1,"elapsedMs":850},"wifi":[],"rslt":"ok"}
```

When the scan is complete:

```json
{
  "req":"wifiscan/results",
  "scan":{"state":"done","id":1,"durMs":2410,"ageMs":120,"count":2,"found":2,"new":0,"lost":0},
  "wifi":[
    {"ssid":"rd01","rssi":-66,"ch1":6,"ch2":0,"auth":"WPA2_PSK","bssid":"aa:aa:9a:17:89:bb","pair":"CCMP","group":"CCMP","new":0},
    {"ssid":"rd01","rssi":-81,"ch1":11,"ch2":0,"auth":"WPA2_PSK","bssid":"aa:aa:9a:17:92:c4","pair":"CCMP","group":"CCMP","new":0}
  ],
  "rslt":"ok"
}
```

Results are cached by the firmware as soon as the scan completes, so `results` can be requested any number of times (and at any later time - use `ageMs` to judge how fresh they are). A scan typically takes a few seconds as all channels are scanned.

#### `scan` status object

| Field | Present | Description |
|-|-|-|
| `state` | always | `idle` (no scan has been started since boot), `scanning` (scan in progress - any results are from the previous scan), `done` (scan completed - results are current) or `failed` (scan could not start or did not complete - see `err`; any results are from the last completed scan) |
| `id` | always | Scan counter, incremented each time a new scan is started (0 before the first scan). A client can use the `id` returned by `start` to confirm that a `done` state refers to the scan it started |
| `elapsedMs` | `scanning` | Time since the scan started |
| `durMs` | `done`, `failed` | How long the scan took |
| `ageMs` | `done`, `failed` | Time since the scan ended |
| `err` | `failed` | Reason for failure: `busy (STA connecting)` or an ESP-IDF error name (e.g. `ESP_ERR_WIFI_NOT_STARTED`) if the scan could not be started, `aborted` if the driver reported that the scan did not complete, `abandoned` if WiFi was paused (see `wifipause`) during the scan |
| `count` | once a scan has completed | Number of access points in the `wifi` list (a maximum of 30 are retained) |
| `found` | once a scan has completed | Number of access points found by the WiFi driver (may exceed `count`) |
| `new` | once a scan has completed | Number of access points (BSSIDs) in the results that were not present in the previous completed scan (0 for the first scan) |
| `lost` | once a scan has completed | Number of access points (BSSIDs) in the previous completed scan which are no longer present (0 for the first scan) |

Note that `count`, `found`, `new` and `lost` always describe the last *completed* scan so, while `state` is `scanning` or `failed`, they (like the `wifi` list) refer to an earlier scan.

#### `wifi` list entries

| Field | Description |
|-|-|
| `ssid` | Network name. A network with several access points (e.g. a mesh network) appears once per access point with the same `ssid` and different `bssid` values |
| `rssi` | Signal strength in dBm. Entries are in the order provided by the ESP-IDF WiFi driver - strongest signal first |
| `ch1` | Primary channel |
| `ch2` | Secondary channel (0 = none, otherwise the ESP-IDF `wifi_second_chan_t` value) |
| `auth` | Authentication mode, e.g. `OPEN`, `WPA2_PSK`, `WPA2_WPA3_PSK` |
| `bssid` | Access point MAC address |
| `pair` | Pairwise cipher, e.g. `CCMP` |
| `group` | Group cipher, e.g. `CCMP` |
| `new` | 1 if this BSSID was not present in the previous completed scan, otherwise 0 (always 0 for the first scan) |

#### Older firmware (RaftCore 1.54.1 and earlier)

Earlier firmware supports the same two operations but with a simpler response:

- There is no `scan` object in any response and no `new` field in the `wifi` entries.
- `wifiscan/start` returns `{"req":"wifiscan/start","rslt":"ok"}` (or `"rslt":"fail"` if the scan could not be started, with no reason given).
- `wifiscan/results` returns `{"req":"wifiscan/results","rslt":"fail"}` while the scan is in progress - this does not indicate an error, just that the results are not ready yet.
- When the scan is complete `wifiscan/results` returns `{"req":"wifiscan/results","wifi":[...],"rslt":"ok"}`.
- Results are not cached - they are read directly from the WiFi driver, which frees its list when it is read. `results` should therefore only be requested **once** after a scan completes - further requests return empty or invalid data.

#### Client polling guidance

Two practical points apply to any client:

- **The link may be unresponsive during the scan.** If the client is connected over WiFi (HTTP or WebSocket) the device generally cannot send or receive while its radio is scanning, so responses (including the response to `wifiscan/start`) may be delayed until the scan ends several seconds later and no `scanning` status will be seen. A client should therefore allow a long response timeout and should not automatically re-send `wifiscan/start` when a response is slow. Repeated `start` requests queued during the scan are all delivered at the moment it completes: current firmware ignores a `start` within 1 second of a scan completing, but firmware without this protection (including older firmware) starts another scan. Over BLE or serial the link remains responsive and the `scanning` state can be observed.
- **A scan cannot be started while WiFi is paused** (see `wifipause` - some systems pause WiFi while a BLE client is connected). `wifiscan/start` fails with an ESP-IDF error such as `ESP_ERR_WIFI_NOT_INIT`. Check with `wifipause/status`, resume WiFi for the scan and pause it again afterwards (the raftjs `wifiScan()` option `resumeWifiIfPaused` does this).

A client can support both current and older firmware using the presence of the `scan` object to distinguish them (the [raftjs](https://github.com/robdobsn/raftjs) `RaftSystemUtils.wifiScan()` method implements this procedure, with an optional progress callback):

1. Send `wifiscan/start`. If the response has `"rslt":"fail"` the scan did not start - `scan.err` (if present) gives the reason and, for `busy (STA connecting)`, it is reasonable to retry after a second or so. If present, note the `scan.id` value.
2. Poll `wifiscan/results` at a modest rate (e.g. every 500-1000 ms) with an overall timeout (e.g. 15 s).
3. For each `results` response:
   - **`scan` object present (current firmware)**: if `scan.state` is `scanning` keep polling (the `wifi` list, if not empty, is from the previous scan and can be shown as interim information); if `done` (and `scan.id` matches the value from step 1) the `wifi` list is the result of the scan; if `failed` stop (or restart the scan) and report `scan.err`.
   - **no `scan` object (older firmware)**: `"rslt":"fail"` means the scan is still in progress so keep polling; `"rslt":"ok"` with a `wifi` list means the scan is complete - keep this list and don't request `results` again as the next request will return an empty list.

### `/wifistart` and `/wifistop` (Start and stop WiFi)

- **Description**: Start or stop WiFi - used when `startMode` is `onDemand` (see [Starting WiFi on demand](#starting-wifi-on-demand)), but `wifistop` also stops WiFi started at setup. Starting WiFi which is already started does nothing. If WiFi is paused (`wifipause`) it starts when resumed. (RaftSysMods versions after 1.29.0)
- **Method**: GET
- **URL Parameters**:
  - `fullScan=1` (`wifistart` only): forget the [fast reconnect](RaftNetworkManagerSettings#fast-reconnect-wifistafastreconnect) access point for this start and scan all channels (of the `wifiBand` band) for the strongest access point.
- **Example**: `/wifistart?fullScan=1`
- **Response**: JSON with success or failure, e.g. `{"req":"wifistart","rslt":"ok"}`. `wifistart` fails if WiFi couldn't be started (e.g. neither `wifiSTAEn` nor `wifiAPEn` is set).

### `/wifiip` (Static IP for this device)

- **Description**: Sets a static IP for the WiFi station of this device. It is kept in NVS (namespace `netman`) and overrides the SysType's `wifiStaticIP`, `wifiStaticGateway`, `wifiStaticNetmask` and `wifiStaticDNS` settings (see [Static IP](RaftNetworkManagerSettings#static-ip)). The setting is applied each time WiFi starts, so it is used from the next WiFi start (`wifistop` then `wifistart`, or a restart or wake from deep sleep). The address must be outside the router's DHCP pool (or reserved for the device). (RaftSysMods versions after 1.29.0)
- **Method**: GET
- **Examples**:
  - `/wifiip/192.168.1.30/192.168.1.1[/netmask[/dns]]` sets the address and gateway. The netmask defaults to `255.255.255.0` and the DNS server to the gateway.
  - `/wifiip/clear` clears it, so the SysType setting (normally DHCP) is used from the next WiFi start. If no static IP is then set, DHCP is started again.
  - `/wifiip` shows the setting.
- **Response**: JSON with the setting, e.g. `{"req":"wifiip/192.168.1.30/192.168.1.1","wifiip":{"wifiStaticIP":"192.168.1.30","wifiStaticGateway":"192.168.1.1"},"rslt":"ok"}`. An address which isn't valid gives `"rslt":"fail"` with `"error":"invalidAddress"`.

### `/wifidiag` (WiFi diagnostics, recovery and link options)

- **Description**: Returns WiFi station link diagnostics. Any parameters given change link options first. Options set this way last until a restart; the initial values come from the `NetMan` `wifiDiag` settings (see [Network Manager Settings](RaftNetworkManagerSettings#wifi-diagnostics-and-recovery-wifidiag)). (RaftCore versions after 1.58.1)
- **Method**: GET
- **Examples**:
  - `/wifidiag` returns the diagnostics.
  - `/wifidiag?txPwr=15` limits the transmit power to 15 dBm.
  - `/wifidiag?bssid=fc:ec:da:11:eb:3b` connects only to that access point (e.g. one node of a mesh); `/wifidiag?bssid=any` clears it.
  - `/wifidiag?logS=60&pingMs=1000` logs a link summary every minute and pings the gateway every second.
- **Response**: JSON with a `diag` object (described below).

The endpoint is also available on the serial console (type `wifidiag`), which is useful when the device can't be reached over WiFi.

#### Options

| Parameter | Description |
|-|-|
| `ps` | Power save mode: `none`, `min` or `max` |
| `txPwr` | Maximum transmit power in dBm (2 to 20, 0 = default) |
| `proto` | PHY protocols: `bgn`, `bg` (no 802.11n, including AMPDU aggregation) or `b`. Reconnects |
| `bw` | Bandwidth: `20` or `40`. Reconnects |
| `pingMs` | Gateway ping interval in ms (0 = off, which also turns off recovery) |
| `pingRecover` | Consecutive gateway ping failures which start a [recovery](#link-recovery) (0 = off) |
| `logS` | Interval of the link summary log line in seconds (0 = off) |
| `bssid` | Connect only to the access point with this BSSID, or `any` to clear. Reconnects. Not stored in flash, so a restart clears it. While set, recovery only reconnects to the same access point |
| `reconnect` | `1` disconnects and reconnects now |
| `simGwFail` | Testing only: `1` treats gateway ping responses after the first one on a connection as failures, `2` treats all of them as failures. Used to exercise recovery |

#### Response fields (`diag`)

| Field | Description |
|-|-|
| `link` | 1 if associated with an access point |
| `rssi`, `ch`, `bssid`, `aid` | Signal strength (dBm), channel, BSSID and association ID of the current access point |
| `phy` | Negotiated PHY mode (ESP-IDF `wifi_phy_mode_t`) |
| `ps`, `txPwr`, `proto`, `bw` | Current power save mode, maximum transmit power (dBm), protocols and bandwidth |
| `upS` | Time since the current connection was made (s) |
| `conn`, `disc`, `discReason` | Number of connections and disconnections since startup, and the last disconnect reason (ESP-IDF `wifi_err_reason_t`, e.g. 2 auth expired, 4 assoc expired, 8 disconnected by the device, 15 4-way handshake timeout) |
| `bcnTO`, `rssiLow` | Beacon timeouts and low-RSSI events |
| `gotIP`, `lostIP` | IP address obtained/lost events |
| `ping` | Gateway pings: `target`, interval `ms`, `sent`, `recv`, last and maximum round-trip times (`rttMs`, `maxRttMs`), `consecFail`, `maxConsecFail`, `lastOkAgoMs`, the recovery threshold `recover` and the number of `recoveries` |
| `recov` | Recovery: number of access point `switches`, number of access points currently `avoided`, any BSSID `lock` (`auto ...` set by recovery or `manual ...` set with `bssid`) and a description of the `last` recovery |
| `logS` | Link summary log interval |
| `heap` | Internal heap free (`int`), minimum since startup (`intMin`) and largest free block (`intMaxBlk`), and free PSRAM (`spiram`). A link which stops passing data while the internal heap is nearly exhausted points to a memory problem rather than WiFi |

Example:

```json
{"req":"/wifidiag","diag":{"link":1,"rssi":-77,"ch":11,"bssid":"fc:ec:da:11:eb:3b","aid":4,"phy":4,"ps":"none","txPwr":15.00,"proto":"bgn","bw":40,"upS":512,"conn":1,"disc":0,"discReason":0,"bcnTO":0,"rssiLow":0,"gotIP":1,"lostIP":0,"ping":{"target":"192.168.86.1","ms":5000,"sent":102,"recv":102,"rttMs":7,"maxRttMs":120,"consecFail":0,"maxConsecFail":0,"lastOkAgoMs":2310,"recover":4,"recoveries":0},"recov":{"switches":0,"avoided":0,"lock":"","last":""},"logS":60,"heap":{"int":192535,"intMin":97560,"intMaxBlk":104448,"spiram":8317776}},"rslt":"ok"}
```

#### Link recovery

An access point can stop passing data for a station while the station stays associated. RSSI and beacons are normal, so the WiFi driver doesn't disconnect and the device would stay unreachable until it is restarted. Recovery detects this and reconnects. It is on by default (RaftCore versions after 1.58.1):

1. **Detection.** The device pings its gateway (every 5 s by default). After 4 consecutive failures while associated (about 20 s) recovery starts.
2. **Scan.** A scan is made without disconnecting.
3. **Switch.** The strongest *other* access point with the same SSID is joined, and the failing access point is avoided by recovery for 10 minutes. If there is no other access point the device reconnects.
4. **Release.** The lock to the new access point is released when that connection is later lost, so normal access point selection resumes. The lock is never stored in flash, so a restart also releases it.

Safeguards:

- Recoveries are at least 60 s apart.
- If the gateway has never responded to a ping since startup, it may not respond to pings at all. A threshold three times longer is then used (about 60 s), and only 3 recovery attempts are made.
- A `bssid` set with `wifidiag` is respected: recovery only reconnects to that access point.

Recoveries are logged as warnings, for example `gateway 192.168.86.1 unreachable for 4 pings while associated with fc:ec:da:11:ef:7d (rssi -75) - recovery 1` and `recovery joining fc:ec:da:11:eb:3b (rssi -77) and avoiding fc:ec:da:11:ef:7d for 600s`. Set `pingMs` to 0 in `wifiDiag` to turn pinging and recovery off.

If recoveries happen regularly on one access point, check the device's transmit power (see [WiFi transmit power](RaftNetworkManagerSettings#wifi-transmit-power)) and its free heap (`heap` above).

---

## Named values

NetMan provides these [named values](SysMods#inter-sysmod-commands-and-named-values) (e.g. `sysModGetNamedValue("NetMan", "connMs", isValid)`):

| Name | Description |
|-|-|
| `RSSI` | WiFi STA RSSI (dBm). Any name starting with `R` gives the RSSI. RaftCore versions after 1.64.0 also read it when the IP address is obtained, so a short connection still reports it |
| `started` | 1 if WiFi is started (or will start when resumed from `wifipause`) |
| `connected` | 1 if connected with an IP address (WiFi or Ethernet) |
| `connMs` | Time (ms) from the latest WiFi start to getting an IP address (0 if not yet) |
| `fastReconnect` | 1 if the latest WiFi start went straight to the remembered access point ([fast reconnect](RaftNetworkManagerSettings#fast-reconnect-wifistafastreconnect)) |
| `fastFallbacks` | Number of times since boot that the remembered access point failed and a scan was made |

`started`, `connected`, `connMs`, `fastReconnect` and `fastFallbacks` are in RaftSysMods versions after 1.29.0.

---

## JSON Status and Debug

### `NetworkManager::getStatusJSON`
Returns the current network status in JSON format, including the system version and connection status.

- **Example**:
  ```json
  {
    "rslt": "ok",
    "v": "1.0.0",
    "hostname": "mydevice"
  }
