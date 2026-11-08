# Raft command-line interface (CLI)

The RaftCLI project installs an executable program on your machine called `raft`. It is partly a wrapper around the Espressif ESP IDF build tools and also provides a consistent developer experience for scaffolding, building, flashing, serial monitoring, remote logging and OTA update of Raft applications, and for managing the files and device type records on a running device over HTTP, WebSocket, USB serial or BLE.

## What RaftCLI does

RaftCLI handles the following tasks so you don't have to interact with ESP IDF directly:

- **SysType resolution** — determines which [SysType](SysTypes) to build (from the `-s` flag, a previously recorded choice, or the first SysType folder found)
- **Build method selection** — automatically chooses Docker or native ESP IDF, with options to override
- **ESP IDF version matching** — reads the required ESP IDF version (`ESP_IDF_VERSION` in `features.cmake`, otherwise the project's `Dockerfile`) and locates a matching local installation for native builds
- **Build variants** — builds the `dev` variant, or `release` with `--release`, which selects the SysType's [`sdkconfig.<variant>.defaults`](RaftBuildProcess#build-variants) files
- **Build invocation** — calls `idf.py -B build/<SysType> build` with the correct environment
- **Flash** — uses `esptool` for flashing
- **Serial Monitor** provides a built-in serial monitor with command history and auto-reconnect, and on a UART chooses and checks the baud rate - see [Serial monitor](#serial-monitor)
- **Remote Logging** provides logging and command handling over an IP (WiFi, etc) link directly to the terminal
- **OTA update** — sends firmware to a device over WiFi/Ethernet
- **Files on a device** — lists, downloads, uploads and mirrors files (including the app's FSImage) on a running device, over HTTP, WebSocket, USB serial or BLE - see [Devices](#devices)
- **Device type records** — chooses the records compiled into the firmware and builds, pushes and checks the [device type file](DeviceTypeSources#raft-cli) on a running device
- **Local library checkouts** — fetches Raft libraries into a project's [`raftdevlibs/`](LocalRaftLibraries) folder for in-place development

For a detailed description of each build stage that happens after RaftCLI invokes the build, see [Raft Build Process](RaftBuildProcess).

## Installation

RaftCLI is written in Rust and installed via:

```
cargo install raftcli
```

You will also need either [Docker](https://docs.docker.com/get-docker/) (for containerised builds) or a locally installed [ESP IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/index.html) (for native builds). For flashing, install esptool:

```
python3 -m pip install esptool
```

## Commands

| Command | Alias | Description |
|-|-|-|
| `raft new <folder>` | `raft n` | Scaffold a new Raft app - see [Creating an app](#creating-an-app) |
| `raft detect` | | The chip, flash size and PSRAM of a connected board (esptool) |
| `raft build` | `raft b` | Build the firmware |
| `raft run` | `raft r` | Build, flash and monitor |
| `raft flash` | `raft f` | Flash without rebuilding (or from a browser: the [Raft Flasher](https://robdobsn.github.io/RaftCore/flash/), below) |
| `raft monitor` | `raft m` | Serial monitor |
| `raft debug <args>` | `raft d` | Debug over IP |
| `raft ota <ip>` | `raft o` | Over-the-air firmware update |
| `raft fs <command> <device>` | | Manage files on a running device: `list` (`ls`), `df`, `get`, `put`, `cat`, `delete` (`rm`), `sync`, `format`; `raft fs <device>` on its own mirrors the built FSImage - see [Devices](#devices) |
| `raft ports` | `raft p` | List serial ports |
| `raft ble scan` | | List the Raft devices in BLE range (name, address, signal strength) |
| `raft esptool <args>` | `raft e` | Run esptool directly |
| `raft devtypes` | `raft dt` | Manage device type records: the selection, checks, and device type files on a running device - see [Selecting Device Types](DeviceTypeSources#raft-cli) |
| `raft libs <command>` | `raft l` | Local development libraries in `raftdevlibs/`: `status` (default), `fetch`, `pull`, `link`, `unlink`, `remove` |
| `raft update-project` | | Bring the `CMakeLists.txt` of an app made by an older `raft new` up to date; with `--set <key=value>`, change one of `raft new`'s answers and update the files made from it |

### Build options

`raft build` and `raft run` take these build options (`raft run` also takes the flash and monitor options):

| Option | Meaning |
|-|-|
| `-s, --sys-type <SYS_TYPE>` | SysType to build (otherwise the last one built, or the first in `systypes/`) |
| `-c, --clean` | Clean the build folder first |
| `-n, --clean-only` | Clean only (`raft build` only) |
| `--docker` / `--no-docker` | Build in Docker, or with a local ESP IDF |
| `-i, --idf-local-build` | Find and use a local ESP IDF of the required version |
| `-e, --esp-idf-path <PATH>` | ESP IDF folder, or the name of an EIM installation, for a local build (remembered) |
| `--idf-version <VERSION>` | ESP IDF version to build with (overrides `ESP_IDF_VERSION` in `features.cmake` and the `Dockerfile`) |
| `--eim-json <FILE>` | The Espressif Installation Manager's `eim_idf.json`, if not in the default location |
| `--release` | Build the release variant (same as `--variant release`) |
| `--variant <NAME>` | Build variant (default `dev`): adds `sdkconfig.<NAME>.defaults` from `systypes/Common` and the SysType, if they exist - see [Build variants](RaftBuildProcess#build-variants) |

The build variant isn't remembered: every build is `dev` unless `--release` or `--variant` is given. When the variant differs from the one a SysType was last built as, its build folder is deleted, so the build is a full one. (RaftCLI versions after 1.32.0, RaftCore versions after 1.67.0)

```
raft build                 # dev
raft build --release       # release
raft run --release -p COM4 # build the release variant, flash and monitor
```

## Serial monitor

`raft monitor` (and `raft run` after flashing) shows what the device sends and sends lines typed at the prompt; ESC exits. `-p` picks the port (otherwise the most likely one), `-l` logs to `./logs`, `-r` turns off reconnection, `--agent-stream` writes to stdout without the terminal UI (status messages on stderr).

### Baud rate

The baud rate only matters on a real UART - a USB-UART adapter (CP210x, FTDI, CH340 ...) or a serial port which isn't USB. The ESP32's own USB port (USB Serial/JTAG or USB CDC, USB vendor ID `303a`) ignores it. (RaftCLI versions after 1.32.0)

- **`-b` given:** that rate is used and never changed.
- **Otherwise, on a UART,** the monitor starts at the first of:
  1. the console rate of the SysType's built firmware (`CONFIG_ESP_CONSOLE_UART_BAUDRATE` in `build/<SysType>/raft/sdkconfig`, when the console is on a UART)
  2. the rate last found working on this adapter
  3. the `-b` given last time (`raft.info`)
  4. 115200

  If the output stays unreadable for over half a second (no log lines, and the byte patterns a UART gives at the wrong rate) it tries other rates (115200, 921600, 460800, 230400, 1000000, 2000000) until log text is readable, showing each change in the output, e.g. `[raft monitor: output unreadable at 115200 - trying 921600 baud]`. Once text has been read only 3 seconds of unreadable output changes the rate again, so binary data and the boot ROM's 115200 output after a reset don't.

The rate found is remembered per adapter (by its USB IDs and serial number) in `monitor_bauds.json` in the user's config folder (`~/.config/raft`, `%APPDATA%\raft` on Windows), so the same adapter starts at the right rate in any project. Under WSL the Windows `raft.exe` chooses the rate, since only it can identify the adapter.

A device with a [development build variant](RaftBuildProcess#build-variants) whose console is on UART0 at 921600 (e.g. so logs survive USB being unplugged) is therefore monitored on a USB-UART adapter with just `raft monitor -p <port>`.

## Creating an app

`raft new` asks for the project name, then the **hardware**, in one of four ways:
- detected from a connected board (esptool reports the chip, flash size and PSRAM in the chip) - the board on `-p/--port`, or the most likely serial port (under WSL through Windows `raft.exe`, or with `-n` a port attached to WSL);
- a dev board from a list, which also gives the I2C connector's pins;
- an Espressif module by its ordering code (e.g. ESP32-S3-WROOM-1-**N8R2**: 8 MB flash, 2 MB PSRAM);
- the chip, with safe defaults if you don't know the rest.

Then:
- **app type:** `general` (the usual defaults) or `battery` (sleeps and wakes to report: WiFi started on demand by the app, fast reconnect to the remembered access point, no access point or mDNS, RaftCore's `wifi-fast-connect` sdkconfig fragment). The type sets the defaults of the questions below; every one can still be changed;
- **wireless connectivity:** WiFi and BLE, WiFi, BLE or none;
- **OTA updates:** two app slots, or one larger one;
- **I2C and sensors:** RaftCore's `common` or `extended` [named sets](DeviceTypeSources#named-sets), all (`raftcore:*`, which leaves out records with a [warning](DeviceTypeSources#records-with-a-warning-_warning-acknowledge) unless added by name), none built in, or no I2C;
- **decoding** of sensors added later from a [device type file](DeviceManagerSettings#device-type-file);
- **a user SysMod.**

A summary shows the partition table and an estimate of the app's size before anything is written.

The answers are saved in the app as `.raftnew.json`:
- `raft new --answers <file>` makes the same app;
- `raft update-project --set flash_size=8` (for example) changes an answer and updates the files that haven't been edited.

The questions, their `--set` keys and the size of each choice are in RaftCLI's README.

**Without WiFi** (connectivity `ble` or `none`), `add_compile_definitions(RAFT_NO_NETWORKING)` in the app's `features.cmake` leaves out:
- the networking SysMods (NetMan, CommandSocket, MQTTMan) and the network loggers;
- the WiFi driver, IP stack and mDNS.

That saves about 700 KB on an ESP32-S3 (RaftCore 1.64.0 and RaftSysMods 1.28.0 and later).

## Devices

`raft fs` and `raft devtypes` reach a running device over any of its connections. The device is named as:

| Device | Connection |
|-|-|
| `192.168.86.52`, `MyDevice.local`, `http://host[:port]` | HTTP: the device's [REST API](RaftCoreAPI) |
| `ws://host[:port][/path]` | The device's WebSocket (path default `/ws`), using [RICREST](RICRESTProtocol) |
| `serial:<port>[@baud]`, e.g. `serial:COM4` | The device's USB serial console, using RICREST alongside the log output ([SerialConsole](RaftSerialConsoleSysMod)). `serial:` on its own picks the port |
| `ble:<name, name prefix or address>` | The device's RICREST BLE service ([BLEManager](RaftBLEManagerSysMod)). `ble:` on its own uses the only Raft device in range |

The device is the first argument, or comes from `-d/--device` or the `RAFT_DEVICE` environment variable:

```bash
raft fs ls 192.168.86.52 -r                       # list every file
raft fs get serial:COM4 config.json               # download
raft fs put ws://MyDevice.local settings.json     # upload (checked with the device's CRC of the file)
raft fs sync ble:Axiom018 ./webui /web --hash     # mirror a folder
raft fs MyDevice.local --dry-run                  # mirror the project's built FSImage
RAFT_DEVICE=serial:COM4 raft devtypes status
```

- Uploads use the [file upload protocol](ProtocolExchange) over WebSocket, serial and BLE, and an HTTP multipart POST over HTTP. Downloads use `filesection` requests ([FileManager](RaftFileManagerSysMod)) on every connection.
- `--fs sd` works with a device's SD card (default `local`).
- Over serial the port is shared with the log: `--show-log` shows it, and `raft monitor` can't have the port open at the same time.
- In WSL, serial and BLE devices are handed to the Windows `raft.exe` (WSL has no USB serial ports or Bluetooth); `-n` uses WSL's own ports.
- Rough speeds with an ESP32-S3: HTTP and WebSocket 20-50 KB/s, USB serial 10-16 KB/s up and about 40 KB/s down, BLE 15-25 KB/s up and 5-8 KB/s down.

### BLE

`raft ble scan` lists the Raft devices in range (those advertising a RICREST BLE service). BLE has been tested on Windows only so far. Connections are made with btleplug; RaftCLI:

- writes the response characteristic's CCCD as notify after subscribing (older firmware doesn't count an indicate-only subscription), and sizes its writes from the MTU;
- remembers each device's address on Windows, so later connections skip the scan;
- always sends `bledisconnect` when it finishes, including on Ctrl-C, because Windows otherwise keeps the link up after a program exits. If RaftCLI is killed, Windows ends the link about 25 s later; devices with RaftSysMods 1.26 or later keep advertising meanwhile ([BLEManager connections](RaftBLEManagerSysMod)).

`--ble-service`, `--ble-cmd` and `--ble-resp` reach devices with other UUIDs, and `--ble-mtu` overrides the MTU.

## Flashing from a browser

The [Raft Flasher](https://robdobsn.github.io/RaftCore/flash/) (raftjs `apps/flasher`) flashes a build over USB from Chrome or Edge, with no tools installed. Pick the project's `build/<SysType>` folder (or its `flasher_args.json` and `.bin` files), or give the URL of an [ESP Web Tools](https://esphome.github.io/esp-web-tools/) manifest. It writes what `raft flash` writes, where it writes it (from `flasher_args.json`), and:

- shows the app's name, version and build date, and the partition table, and checks each image fits its partition and the build is for the board's chip;
- flashes everything, the firmware only (keeping the file system, as `raft flash --no-fs`), or the file system image only, optionally erasing the flash first;
- checks each image after writing it (MD5), then restarts the board.

Writing the file system image replaces the device's files, among them its [device type file](DeviceManagerSettings#device-type-file) and saved device settings.

## Local development library checkouts

`raft libs` (`raft l`) manages a project's [`raftdevlibs/`](LocalRaftLibraries) folder, where the Raft build system picks up library checkouts in place of the normal GitHub fetch. A library there is either a clone made for the project or a link (symlink, or a junction on Windows) to a repo kept elsewhere.

```bash
raft l                                         # status of each library (clone or link, branch, ahead/behind, changes)
raft l fetch                                   # clone the libraries in RAFT_COMPONENTS at main, or update existing clones
raft l fetch --branch v1.44.1 --libs RaftCore  # pin a library to a tag
raft l fetch --account my-fork --libs RaftCore # fetch from a fork
raft l pull                                    # fast-forward pull every clean library
raft l link ../../raft                         # link repos from a folder (relative to the app folder)
raft l unlink                                  # remove links (the linked repos aren't changed)
raft l remove --libs RaftI2C                   # delete a clone (refused if it holds local work, unless --force)
```

`fetch` stops before updating a clone with uncommitted changes unless `--force` is given, and never changes linked repos. After a library is added to or removed from `raftdevlibs`, the next `raft build` recreates the SysType's build folder.

See [Local Raft Development Libraries](LocalRaftLibraries) and the [Library Developer Guide](RaftLibraryDeveloperGuide) for what `raftdevlibs/` does at build time.

## Persistent settings

Several options are remembered between invocations — `-p` serial port, `-b` monitor baud, `-f` flash baud, `-v` vendor ID, and `--no-fs`/`--fs` — saved to `build/raft.info` after a successful run. Specify the option again to override the saved value. A saved `-b` is only the starting point of a later monitor session that doesn't give `-b` (see [Baud rate](#baud-rate)). For each SysType the ESP IDF version, the libraries used from `raftdevlibs` and the [build variant](#build-options) are recorded too, and the build folder is recreated when any of them changes. The monitor's per-adapter baud rates are kept in the user's config folder instead, as an adapter belongs to the bench rather than a project.

Full documentation including all command options [is available in the RaftCLI README](https://github.com/robdobsn/RaftCLI#raft-cli-command-line-interface).
