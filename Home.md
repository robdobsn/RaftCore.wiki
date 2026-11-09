# Raft

Raft is an opinionated framework for embedded development. It picks up where the Arduino libraries stop and builds on the basic ideas of `setup()` and `loop()` to enable even the most complex applications to be built. Raft simplifies:

- Cooperative multi-tasking
- Configuration (smart, JSON-based)
- Networking (WiFi, BLE, Ethernet, serial)
- Communications (REST, WebSockets, MQTT, file transfer, BLE GATT)
- OTA update (unified mechanism over BLE, WiFi or serial)
- Web server (static files, REST API, WebSockets, SSE)
- I2C bus (auto-detection, identification, polling, recovery)
- Modular design (mix and match capabilities; few interdependencies)

> Raft builds on Arduino `setup()` and `loop()` for configuration and async operations, and is opinionated about Convention over Configuration: most of what every connected device needs is provided by default, and configured with a single JSON document.

Raft currently targets the ESP32 family (ESP32, ESP32-S3, ESP32-C3, ESP32-C6) on top of ESP IDF.

---

## Common Tasks

Short, task-focused guides that link to the reference pages for detail:

- [Changing Which Devices Your Firmware Supports](ChangingDeviceTypeSupport) — add, remove or adjust the I2C sensors and other device types a build recognises, or add them to a device without rebuilding

## 1. Getting Started

- [Quick Start](QuickStart) — scaffold and build your first Raft app with [Raft CLI](RaftCLI)
- [Raft Architecture at a Glance](RaftArchitecture) — one-page system overview
- [Writing Your First SysMod](WritingYourFirstSysMod) — end-to-end tutorial

## 2. Scaffolding and Building

- [Raft CLI](RaftCLI) — the `raft` command-line tool
- [SysTypes](SysTypes) — variant-aware build configuration
- [Top-Level SysType Configuration](TopLevelSysTypeConfig) — keys at the root of the SysType JSON
- [Raft Build Process](RaftBuildProcess) — what happens between `raft build` and a flashed binary
- [WebUI Build Pipeline](WebUIBuildPipeline) — parcel/npm flow that bundles the Web UI into the FS image
- [File System](FileSystem) — LittleFS / SPIFFS / SD, including data files in the build, runtime API, and [keeping file system work off the main loop](FileSystem#keeping-file-system-work-off-the-main-loop) (the file system worker, flash write stalls, write pacing)
- [Partitions and Flash Layout](PartitionsAndFlashLayout) — partition tables, OTA slot sizing, NVS
- [Local Raft Development Libraries](LocalRaftLibraries) — overriding fetched components with local checkouts
- [Library Developer Guide](RaftLibraryDeveloperGuide) — unit tests, examples, `raftdevlibs/`, `linux_unit_tests/` and `devdocs/` conventions for working *on* a Raft library

## 3. Raft Architecture

- [Architecture at a Glance](RaftArchitecture) — one-page system overview with diagram
- [SysMods](SysMods) — anatomy of a Raft module
- [SysManager](RaftSysManager) — the supervisor that owns SysMods; [keeping the main loop short](RaftSysManager#keeping-the-main-loop-short) and slow SysMod reporting
- [Configuration](Configuration) — configuration layering and access
- [JSON / RaftJson](JSON) — the JSON parser used everywhere
- [Advanced RaftJson](RaftJsonAdvanced) — chaining, prefix views, NVS, change callbacks
- [Communications Stack Overview](CommunicationsStackOverview) — channels, codecs, ProtocolExchange, REST endpoints

## 4. Built-in SysMods

Networking and connectivity:
- [NetworkManager](RaftNetworkManagerSysMod) ([settings](RaftNetworkManagerSettings), [WiFi troubleshooting](WiFiLinkTroubleshooting))
- [BLEManager](RaftBLEManagerSysMod) ([settings](RaftBLEManagerSettings))
- [WebServer](RaftWebServerSysMod)
- [MQTTManager](RaftMQTTManagerSysMod)

Comms channels:
- [SerialConsole](RaftSerialConsoleSysMod), [CommandSerial](RaftCommandSerialSysMod), [CommandSocket](RaftCommandSocketSysMod), [CommandFile](RaftCommandFileSysMod)

Files, logging and updates:
- [FileManager](RaftFileManagerSysMod)
- [LogManager](RaftLogManagerSysMod) / [Remote Logging](RaftRemoteLogging)
- [ESPOTAUpdate](RaftESPOTAUpdateSysMod)

Publishing and state:
- [StatePublisher](RaftStatePublisherSysMod) ([settings](RaftStatePublisherSettings))
- [Registering as a Data Source](RegisteringAsADataSource)

Devices and buses:
- See section 6 below.

## 5. Communications and Protocols

- [Adding REST API Endpoints](RaftRestAPIEndpoints) — register endpoints from your SysMod
- [Adding a Comms Channel](AddingACommsChannel) — expose a transport as a Raft channel
- [Adding an I2C Device Type](AddingAnI2CDeviceType) — plug-and-play support for a new I²C sensor
- [Built-in REST Endpoints](RaftCoreAPI) — endpoints provided by Raft core/SysMods
- Subscription / publish endpoints *(see [RaftSysModAPI](RaftSysModAPI))*
- [Comms Channels](CommsChannels) — channel registration, transports, message flow
- [ProtocolExchange](ProtocolExchange) — the dispatch hub for non-HTTP requests
- [RICREST Protocol](RICRESTProtocol) — wire formats used over BLE, serial and sockets
- [Real-Time Streams](RealTimeStreams) — open-ended RICREST streams for low-latency bidirectional data
- [File Download Protocol (OKTO)](FileDownloadProtocol) — downloads, and uploads (`ufStart`)
- [File transfers over RICREST](RICRESTProtocol#file-transfers) — upload and download message flow as clients see it
- [OTA Update Flow](OTAUpdateFlow) — end-to-end view of HTTP-direct + file-stream firmware updates
- File upload over HTTP — see [FileManager SysMod](RaftFileManagerSysMod) (`fileupload`)
- OTA update — see [ESPOTAUpdate SysMod](RaftESPOTAUpdateSysMod)

## 6. Devices and Buses

- [DeviceManager](DeviceManager) ([settings](DeviceManagerSettings), [REST API](DeviceManagerRESTAPI))
- [Device Factory and Classes](DeviceFactoryAndClasses)
- [Device Type Record Format](DeviceTypeRecordFormat)
- [Selecting Device Types](DeviceTypeSources) — one file per record, `DeviceTypeSources.json`
- [Adding an I2C Device Type](AddingAnI2CDeviceType) — step-by-step tutorial
- [Device Data Publishing](DeviceDataPublishing)
- [Data Logger](DataLogger)
- I2C:
  - [I2C Bus](I2CBus)
  - [I2C Device Scanning](I2CDeviceScanning)
  - [I2C Device Identification and Polling](I2CDeviceIdentificationAndPolling)
- MotorControl:
  - [Overview](RaftMotorControlOverview)
  - [Configuration](RaftMotorControlConfiguration)
  - [Commands](RaftMotorControlCommands)
- [Camera (RaftCamera)](RaftCamera) — JPEG captures to flash or SD, interval captures, published frames

## 7. ROS 2 (RaftROS)

- [RaftROS](RaftROS) — a Raft application as a native ROS 2 node: auto-published device topics, services, parameters, `/api/ros`
- [RaftROS Serial Link](RaftROSSerialLink) — the Zenoh session over the USB cable, switched on and off at run time
- [Console Port Sharing](ConsolePortSharing) — `RaftConsolePort`, how a binary link takes the console's port

## 8. Helper Classes and Utilities

- [Helper Classes Index](RaftHelperClasses) — RingBuffer, ThreadSafeQueue, ExpressionEval, NumericalFilters, DebounceButton, MiniHDLC, NamedValueProvider, SupervisorStats, ConfigPinMap, StatusIndicator, DNSResolver, ArPreferences, libb64
- [LEDPixels](RaftCoreLEDPixels) ([JSON config](LEDPixelsJSONConfig))
- [Console Port Sharing](ConsolePortSharing) — `RaftConsolePort`

## 9. Reference

- [Built-in REST endpoint list](RaftCoreAPI)
- [SysMod settings index](RaftSysModSettings)
- [Full API list](RaftFullAPIList)
- [SysManager settings](RaftSysManagerSettings)

## 10. Operations and Tooling

- [Remote Logging](RaftRemoteLogging) — `raft debug` and the `RaftRemote` log destination
- [Raft CLI](RaftCLI) — flash, monitor, OTA, debug, and files and device type records on a running device over HTTP, WebSocket, serial or BLE
- [Raft Web Apps](RaftWebApps) — the [Device Types app](https://robdobsn.github.io/RaftCore/devtypes/app/) and the [Raft Flasher](https://robdobsn.github.io/RaftCore/flash/), in the browser with nothing to install

---

## Repository map

The Raft framework is split across several repositories:

| Repo | Contents |
|---|---|
| [RaftCore](https://github.com/robdobsn/RaftCore) | Framework core: SysManager, SysMod base, comms stack, configuration, helper classes |
| [RaftSysMods](https://github.com/robdobsn/RaftSysMods) | Built-in SysMods: BLE, Network, MQTT, FileManager, LogManager, OTA, comms channels |
| [RaftI2C](https://github.com/robdobsn/RaftI2C) | I2C bus driver, device scanning, identification, polling |
| [RaftWebServer](https://github.com/robdobsn/RaftWebServer) | HTTP / WebSocket / SSE web server with REST, static-file and upload handlers |
| [RaftROS](https://github.com/robdobsn/RaftROS) | ROS 2 node SysMod (Zenoh, RTPS), device auto-publishing, services, parameters |
| [RaftCamera](https://github.com/robdobsn/RaftCamera) | Camera SysMod (esp32-camera): still captures, interval captures, published frames |
| [RaftCLI](https://github.com/robdobsn/RaftCLI) | The `raft` command-line tool: scaffold, build, flash, monitor, OTA, and device files and type records |

Each repo also has a `devdocs/` folder with internal design notes that may be promoted into this wiki over time.

## Licences

The Raft libraries are MIT licensed. RaftCore also contains some third-party code and device type records with settings from third-party drivers: its [THIRD_PARTY_NOTICES.md](https://github.com/robdobsn/RaftCore/blob/main/THIRD_PARTY_NOTICES.md) lists them with their licences, and the notices a product built with Raft should include in its documentation (with those of ESP-IDF and the other libraries it uses).
