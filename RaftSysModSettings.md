# Raft SysMod Settings

Each Raft SysMod is configured via a section of the [SysType](SysTypes) JSON document keyed by the SysMod's registered name. The pages below describe the configuration keys accepted by the standard SysMods supplied in `RaftCore` and `RaftSysMods`.

For an overview of how SysMod configuration is loaded, layered, and applied, see [Configuration](Configuration) and [SysTypes](SysTypes).

## Settings reference by SysMod

| SysMod | Default config key | Settings page |
|---|---|---|
| SysManager | `SysManager` | [SysManager Settings](RaftSysManagerSettings) |
| NetworkManager | `NetMan` | [Network Manager Settings](RaftNetworkManagerSettings) |
| BLEManager | `BLEMan` | [BLE Manager Settings](RaftBLEManagerSettings) |
| StatePublisher | `Publish` | [State Publisher Settings](RaftStatePublisherSettings) |
| DeviceManager | `DevMan` | [Device Manager Settings](DeviceManagerSettings) |
| LogManager (RaftRemote) | `LogManager` | See [Remote Logging](RaftRemoteLogging) |

## Top-level SysType keys

Some configuration values live at the top level of the SysType document rather than inside a per-SysMod section (e.g. `SystemName`, `SystemVersion`, `DefaultName`). These are documented in [Top Level SysType Configuration](TopLevelSysTypeConfig).

## SysMod-specific documentation

For the runtime behaviour and REST API surface of each SysMod, see the per-SysMod documentation pages listed in [Home](Home).
