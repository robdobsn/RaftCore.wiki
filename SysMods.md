# SysMods

SysMods are a core part of the Raft architecture. They modularize system functionality into independent components that are created, configured, and supervised by the SysManager. This keeps system behavior composable and lets applications mix and match capabilities without tightly coupling modules together.

Examples of SysMods include [StatePublisher](RaftStatePublisherSysMod), [DeviceManager](DeviceManager), and [NetworkManager](RaftNetworkManagerSysMod) (plus many more across the RaftCore and RaftSysMods libraries). Each SysMod owns its own setup and runtime behavior and can expose status, commands, and configuration to the rest of the system.

The sections below explain the anatomy and lifecycle of a SysMod, the base-class API, and how SysMods interact with configuration, publishing, and other modules.

## Raft Library SysMods

The Raft libraries (RaftCore, RaftSysMods, RaftI2C, etc) provide SysMods handling:
* Networking (WiFi, Web serving, WebSockets, ethernet, BLE, MQTT)
* File and log management
* Publish/subscribe and other communications management
* Web server functionality
* I2C bus management

## SysMod Anatomy

Each SysMod is defined by a C++ class which is derived from the base-class RaftSysMod. The SysMod class should define its own setup() and loop() functions and these are analogous to the setup() and loop() in an Arduino appliation. Initialisation of the resources to be used by the SysMod (such as GPIO pin configuration, use of any system resources like SPI or I2S, etc) should also be done in the setup() function. 

The other important functions in a SysMod are the constructor and destructor. The constructor of a SysMod receives configuration information which is generally passed down to the base-class - in addition the constructor can perform operations that will endure for the lifetime of the SysMod. The destructor can be used to clean-up any resources that the SysMod has used but, in many cases, will never be called as most embedded applications will leave SysMods in place for the lifetime of the application.

The Raft run-time performs construction and configuration of all SysMods. It also maintains a list of active SysMods and allows asynchronous operation of each SysMod by frequently calling its loop() function.

## SysMod Interface Overview

The RaftSysMod base class defines the common interface used by the SysManager and other SysMods. This section groups the API by topic so you can decide which methods to implement and which helpers to use.

### Lifecycle and management

- constructor and destructor: create and tear down module-owned resources (most embedded apps keep SysMods alive for the lifetime of the system).
- [`setup()`](SysMods#writing-sysmods): one-time initialization called by the SysManager during system setup.
- [`postSetup()`](RaftSysModAPI#postsetup): called once after all SysMods have completed setup; use this for cross-module wiring that requires other SysMods to be ready.
- [`loop()`](SysMods#writing-sysmods): frequent cooperative processing; keep it short to avoid starving other SysMods.
- [`addRestAPIEndpoints()`](RaftRestAPIEndpoints): register REST endpoints with the system REST endpoint manager.
- [`addCommsChannels()`](AddingACommsChannel): register communications channels with the [communications core](CommsChannels).
- [`isBusy()`](RaftSysModAPI#isbusy): override to indicate long-running activity so the system can show or manage busy state.

### Configuration access

SysMods read their configuration from the SysType JSON under a per-module prefix. RaftSysMod provides typed helpers:

- [`configGetInt()`, `configGetLong()`, `configGetDouble()`, `configGetBool()`](JSON#accessing-typed-values): get primitive values with defaults.
- [`configGetString()`](JSON#accessing-typed-values): get string values with a default.
- [`configGetType()`](JSON#querying-types-and-shape): query the JSON type at a path, including array length.
- [`configGetArrayElems()`](JSON#arrays-and-iteration): read string arrays into a list.
- [`configRegisterChangeCallback()`](RaftJsonAdvanced#change-callbacks): subscribe to configuration updates.
- [`configGetConfig()`](RaftJsonAdvanced): access the raw configuration interface.
- [`modConfig()`](RaftJsonAdvanced#mutable-config-overlay): access the modifiable config interface (same underlying config, with mutable namespace support).

For the broader configuration model see [Configuration](Configuration).

### Status and diagnostics

- [`getStatusJSON()`](RaftSysModAPI#getstatusjson): return a JSON status string used by system-level status reporting.
- [`getDebugJSON()`](RaftSysModAPI#getdebugjson): return extra debug info as JSON (optional).
- [`getSystemName()`, `getSystemUniqueString()`, `getFriendlyName()`](RaftSysModAPI#system-identity): helpers that expose system identity data to the SysMod.

### Inter-SysMod commands and named values

SysMods can exchange commands and query or set named values without tightly coupling to other module types.

- [`receiveCmdJSON()`](RaftSysModAPI#receivecmdjson): handle an inbound JSON command sent to this SysMod.
- [`sysModSendCmdJSON()`](RaftSysModAPI#sysmodsendcmdjson): send a JSON command to another SysMod.
- [`getNamedValue()` / `setNamedValue()`](RaftSysModAPI#named-values): get or set numeric values by name in this SysMod.
- [`getNamedString()` / `setNamedString()`](RaftSysModAPI#named-values): get or set string values by name in this SysMod.
- [`sysModGetNamedValue()` / `sysModGetNamedString()`](RaftSysModAPI#named-values): query named values from other SysMods.

#### Commands sent to all SysMods

`getSysManager()->sendCmdJSON(nullptr, cmdJSON)` sends a command to every SysMod. Two are in use. A SysMod that doesn't handle a command returns `RAFT_INVALID_OPERATION`, and one that treats any command it receives as data should ignore these.

| Command | Sent by | Meaning |
|-|-|-|
| `{"cmd":"shutdown","isRestart":0\|1,"reason":"..."}` | [`notifyOfShutdown()`](RaftSysManager#void-notifyofshutdownbool-isrestart--true-const-char-reasonornull--nullptr), so every `systemRestart()` (RaftCore after 1.65.0) | The system is about to restart or power down, e.g. close any open file. `reason` is optional |
| `{"cmd":"lowPower","enable":1\|0,"reason":"..."}` | The application | Entering (`enable` 1, the default) or leaving (`enable` 0) a low-power mode. [BLEManager](RaftBLEManagerSysMod#stopping-ble-for-a-low-power-mode) and [NetworkManager](RaftNetworkManagerSysMod#starting-wifi-on-demand) handle it (RaftSysMods after 1.30.0); the framework doesn't send it itself |

### Status change callbacks

SysMods can react to module online/offline transitions.

- [`setStatusChangeCB()`](RaftSysModAPI#status-change-callbacks): register callbacks for this SysMod's status changes.
- [`clearStatusChangeCBs()`](RaftSysModAPI#status-change-callbacks): clear callbacks for this SysMod.
- [`sysModSetStatusChangeCB()`](RaftSysModAPI#status-change-callbacks): register a callback for another SysMod's status changes.

### Publishing and state detection

SysMods can publish data and participate in state change detection via the SysManager:

- [`registerDataSource()`](RegisteringAsADataSource): provide a message generator callback for a publish topic and an optional state-change detector callback. See also [Device Data Publishing](DeviceDataPublishing) and the [StatePublisher SysMod](RaftStatePublisherSysMod).

### File and stream handling

SysMods can optionally handle file or stream transfers, for example firmware updates or asset uploads.

- [`fileStreamStart()`](ProtocolExchange): called when a file/stream begins.
- [`fileStreamDataBlock()`](ProtocolExchange): called for each data block.
- [`fileStreamCancelEnd()`](ProtocolExchange): called for normal completion or cancellation.
- `isSystemMainFWUpdate()`, `isSystemFileTransferring()`, `isSystemStreaming()`: helpers to query current system transfer activity. See [File Download Protocol](FileDownloadProtocol) for the wire-level details.

## Publishing State

SysMods can publish their state. To do this they need to register with the SysManager as a data source:

[Registering as a Data Source](RegisteringAsADataSource)

## Writing SysMods

SysMods should be written so that they accomplish whatever activity they need to perform inside the loop() function and they should return from this function as quickly as possible. This is to allow other SysMods to run frequently too as all of the SysMods are effectively working co-operatively to give the semblance of multi-tasking. Ideally a SysMod's loop() function should return within a few milliseconds and staying in a loop() function for more than 50ms will negatively impact the performance of the application in many cases.

For many applications it won't be difficult to get loop() functions to return quickly. But in some cases it can be more difficult to achieve - e.g. when waiting for communication from a slow peripheral or doing some long computation. In these cases there are a number of ways to write the loop() function so that it returns quickly:

* A finite-state-machine (FSM) can be used to deal with the problem of "waiting-around for something to happen" by remembering that we are in a waiting state and then checking each time loop() is called to see if the program can progress to a different state. A couple of resources on this are [Implementing Finite State Machines in Embedded Systems](https://www.embedded.com/implementing-finite-state-machines-in-embedded-systems/) and [Finite State Machines in Embedded Applications](https://courses.washington.edu/mengr477/resources/StateMachine.pdf). This is generally a good approach if you are handling communication with a peripheral.

* A separate task can be started (generally this would be done in the setup() function) and this task can be given the job of handling the asynchronous activity. If, for instance, you need to collect data from a data collection device like the Analog-to-Digital converter in the ESP32, then you might find this a better approach as the time between samples will probably be more consistent than the FSM approach.

## SysMod configuration

When a SysMod's setup() function is called it has access to a config object (simply called config) which permits access to the SysType JSON information. See the [Configuration section](Configuration) for more details on how this works.

## Comparison with Arduino setup() and loop() functions
Each Raft SysMod has the following methods (functions):
* setup() - this performs the same purpose as the setup() function of an Arduino program. It provides the SysMod with the opportunity to configure hardware and other functionality on system start-up
* loop() - this performs the same purpose as the loop() function of an Arduino program. It is called as frequently as is possible based on the performance of the microcontroller and the time taken to call the loop() functions of all of the other SysMods. Care should be taken to ensure that the loop() function of each SysMod returns as quickly as possible.