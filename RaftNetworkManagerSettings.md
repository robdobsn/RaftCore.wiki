## NetworkManager Settings

| Setting  | Description  | Type  | Default  | Example  |
|-|-|-|-|-|
| `enableEthernet`  | Enables or disables Ethernet functionality.  | boolean  | `false`  | `true`  |
| `enableWifiSTAMode`  | Enables or disables WiFi in STA (Station) mode.  | boolean  | `false`  | `true`  |
| `enableWifiAPMode`  | Enables or disables WiFi in AP (Access Point) mode.  | boolean  | `false`  | `true`  |
| `defaultHostname`  | The default hostname for the system.  | string  | `""`  | `"myDevice"`  |
| `wifiSTAScanThreshold`  | The WiFi STA scan threshold based on authentication mode.  | wifi_auth_mode_t  | `WIFI_AUTH_WPA2_PSK`  | `WIFI_AUTH_OPEN`  |
| `wifiSTAConnectBySignal`  | WiFi STA access point selection. When `true` all channels are scanned and the strongest access point with the configured SSID is joined. When `false` ESP-IDF's fast scan is used, which joins the first matching access point found (possibly a weak one on a network with multiple access points) but connects a little faster. (RaftCore versions after 1.54.1)  | boolean  | `true`  | `false`  |
| `wifiTxPowerDbm`  | Maximum WiFi transmit power in dBm (2 to 20). 0 leaves the ESP-IDF default (20 dBm). Applied before the first connection. Some boards need this limited: see [WiFi transmit power](#wifi-transmit-power) below. (RaftCore versions after 1.58.1)  | int  | `0`  | `15`  |
| `wifiDiag`  | WiFi link diagnostics, recovery and link options, as an object. See [WiFi diagnostics and recovery](#wifi-diagnostics-and-recovery-wifidiag) below. (RaftCore versions after 1.58.1)  | object  | see below  | `{"logS": 60}`  |
| `wifiAPAuthMode`  | The WiFi AP authentication mode.  | wifi_auth_mode_t  | `WIFI_AUTH_WPA2_PSK`  | `WIFI_AUTH_WPA3_PSK`  |
| `wifiAPMaxConn`  | The maximum number of connections allowed on the WiFi AP.  | uint32_t  | `4`  | `10`  |
| `wifiAPChannel`  | The WiFi AP channel number.  | uint32_t  | `1`  | `6`  |
| `ethLanChip`  | The type of Ethernet chip used.  | EthLanChip enum  | `ETH_CHIP_TYPE_NONE`  | `ETH_CHIP_TYPE_LAN87XX`  |
| `powerPin`  | GPIO pin used to control power for the Ethernet chip (not specified or -1 if not used).  | int  | `-1`  | `5`  |
| `smiMDCPin`  | GPIO pin used for SMI MDC (Management Data Clock) in Ethernet (not specified or -1 if not used).  | int  | `-1`  | `23`  |
| `smiMDIOPin`  | GPIO pin used for SMI MDIO (Management Data Input/Output) in Ethernet (not specified or -1 if not used).  | int  | `-1`  | `18`  |
| `phyAddr`  | The address of the Ethernet PHY.  | int  | `0`  | `1`  |
| `phyRstPin`  | GPIO pin used to reset the Ethernet PHY (not specified or -1 if not used).  | int  | `-1`  | `16`  |
| `ntpServer`  | The NTP server used for time synchronization.  | string  | `"pool.ntp.org"`  | `"time.google.com"`  |
| `timezone`  | The timezone used for the system clock.  | string  | `"UTC"`  | `"PST"`  |
| `enableMDNS`  | Enables or disables mDNS (Multicast DNS) functionality.  | boolean  | `true`  | `false`  |

### WiFi Authentication Modes (`wifiSTAScanThreshold`, `wifiAPAuthMode`)

| Auth Mode  | Description  |
|-|-|
| `WIFI_AUTH_OPEN`  | No authentication (open network).  |
| `WIFI_AUTH_WEP`  | Wired Equivalent Privacy (WEP) encryption.  |
| `WIFI_AUTH_WPA_PSK`  | WPA Pre-Shared Key (WPA-Personal).  |
| `WIFI_AUTH_WPA2_PSK`  | WPA2 Pre-Shared Key (WPA2-Personal).  |
| `WIFI_AUTH_WPA_WPA2_PSK`  | WPA/WPA2 mixed mode.  |
| `WIFI_AUTH_WPA3_PSK`  | WPA3 Pre-Shared Key (WPA3-Personal).  |
| `WIFI_AUTH_WPA2_WPA3_PSK`  | WPA2/WPA3 mixed mode.  |
| `WIFI_AUTH_WAPI_PSK`  | WAPI (WLAN Authentication and Privacy Infrastructure).  |
| `WIFI_AUTH_WPA2_ENTERPRISE`  | WPA2 Enterprise (using EAP).  |

### Ethernet LAN Chip Types (`ethLanChip`)

| Chip Type  | Description  |
|-|-|
| `ETH_CHIP_TYPE_NONE`  | No Ethernet chip is used.  |
| `ETH_CHIP_TYPE_LAN87XX`  | LAN87XX Ethernet chip series.  |

### WiFi transmit power

Some boards transmit a poor signal at the ESP-IDF default power (20 dBm). Access points then decode their frames badly. Typical symptoms:

- **Failed connections:** the connection never completes. Disconnect reasons include 2 (authentication expired), 4 (association expired) and 15 (4-way handshake timeout).
- **Associated but no data:** the device stays associated and reports a good RSSI, but no data gets through in either direction. Pings to the gateway from the device also fail.
- **On the access point:** a much lower received signal than at the start of the connection. A low receive rate (e.g. 5.5 Mbps on 2.4 GHz). UniFi reports "AP/Client Signal Balance: Poor".

Example: a UM FeatherS3 couldn't connect to a nearby access point at 20 dBm, but connected first time at 15, 11 and 8 dBm. Other ESP32-S3 devices on the same access point were unaffected. Unexpected Maker also recommend a lower transmit power for some of their boards.

Measured on the FeatherS3, with a 3-minute load test at each setting (download = the device transmits):

| Access point | 20 dBm | 15 dBm | 11 dBm | 8 dBm |
|-|-|-|-|-|
| Near (device sees -71 dBm) | no connection | 198 kB/s, RTT 6 ms | 213 kB/s, 7 ms | 193 kB/s, 11 ms |
| Far (device sees -82 dBm) | 76 kB/s, RTT 27 ms | **438 kB/s, 8 ms** | 324 kB/s, 12 ms | 310 kB/s, 17 ms |

Even on the far access point, where it does connect, 20 dBm gave less than a fifth of the throughput of 15 dBm. The FeatherS3 SysTypes in the RaftROS examples use `"wifiTxPowerDbm": 15`.

Boards using Espressif modules are generally fine at the default power. In the same test an ESP32-S3 WROOM module (in a SandBot) worked at every power, and 20 dBm gave its best results (229 kB/s, RTT 7 ms; 15 dBm: 236 kB/s, 10 ms; 8 dBm: 203 kB/s, 13 ms). So only limit the power on boards which show the symptoms above.

**Choosing a value:**

- Use the highest power that is reliable, since a lower power reduces range.
- `wifidiag?txPwr=N` changes the power at runtime, so values can be tried without rebuilding (see [`wifidiag`](RaftNetworkManagerSysMod#wifidiag-wifi-diagnostics-recovery-and-link-options)).
- The test scripts in RaftCore `unit_tests/wifi_link_hw` include `txpower_matrix.py`. It measures connection, ping loss and throughput for each access point and power.
- Then set `wifiTxPowerDbm` in the SysType's `NetMan` settings, e.g. `"wifiTxPowerDbm": 15`.

### WiFi diagnostics and recovery (`wifiDiag`)

The `wifiDiag` object sets the initial WiFi diagnostics, recovery and link options. All fields are optional, and they can also be changed at runtime with the [`wifidiag`](RaftNetworkManagerSysMod#wifidiag-wifi-diagnostics-recovery-and-link-options) endpoint. A `txPwr` here overrides `wifiTxPowerDbm`.

| Field  | Description  | Default  |
|-|-|-|
| `pingMs`  | Interval of pings from the device to its gateway in ms. These detect a link which has stopped passing data. 0 turns off pinging and recovery.  | `5000`  |
| `pingRecover`  | Recover after this many consecutive failed gateway pings while associated (0 = off). See [recovery](RaftNetworkManagerSysMod#link-recovery).  | `4`  |
| `logS`  | Interval of a one-line link summary in the log in seconds (0 = off).  | `0`  |
| `ps`  | WiFi power save mode: `none`, `min` or `max`. Applied after each connection.  | `none`  |
| `txPwr`  | Maximum transmit power in dBm (2 to 20, 0 = default).  | `0`  |
| `proto`  | PHY protocols: `bgn`, `bg` (no 802.11n, including AMPDU aggregation) or `b`.  | `bgn`  |
| `bw`  | Bandwidth: `20` or `40` MHz.  | ESP-IDF default  |

Example:

```json
"NetMan": {
    "wifiSTAEn": 1,
    "wifiTxPowerDbm": 15,
    "wifiDiag": {
        "logS": 60
    }
}
```
