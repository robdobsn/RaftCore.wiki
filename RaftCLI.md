# Raft command-line interface (CLI)

The RaftCLI project installs an executable program on your machine called `raft`. It is partly a wrapper around the Espressif ESP IDF build tools and also provides a consistent developer experience for scaffolding, building, flashing, serial monitoring, remote logging and OTA update of Raft applications.

## What RaftCLI does

RaftCLI handles the following tasks so you don't have to interact with ESP IDF directly:

- **SysType resolution** — determines which [SysType](SysTypes) to build (from the `-s` flag, a previously recorded choice, or the first SysType folder found)
- **Build method selection** — automatically chooses Docker or native ESP IDF, with options to override
- **ESP IDF version matching** — reads the required ESP IDF version from the project's `Dockerfile` and locates a matching local installation for native builds
- **Build invocation** — calls `idf.py -B build/<SysType> build` with the correct environment
- **Flash** — uses `esptool` for flashing
- **Serial Monitor** provides a built-in serial monitor with command history and auto-reconnect
- **Remote Logging** provides logging and command handling over an IP (WiFi, etc) link directly to the terminal
- **OTA update** — sends firmware to a device over WiFi/Ethernet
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
| `raft new <folder>` | `raft n` | Scaffold a new Raft app |
| `raft build` | `raft b` | Build the firmware |
| `raft run` | `raft r` | Build, flash and monitor |
| `raft flash` | `raft f` | Flash without rebuilding (or from a browser: the [Raft Flasher](https://robdobsn.github.io/RaftCore/flash/), below) |
| `raft monitor` | `raft m` | Serial monitor |
| `raft debug <args>` | `raft d` | Debug over IP |
| `raft ota <ip>` | `raft o` | Over-the-air firmware update |
| `raft ports` | `raft p` | List serial ports |
| `raft esptool <args>` | `raft e` | Run esptool directly |
| `raft devtypes` | `raft dt` | Manage device type records: the selection, checks, and device type files on a running device - see [Selecting Device Types](DeviceTypeSources#raft-cli) |
| `raft libs` | `raft l` | Fetch Raft libraries into `raftdevlibs/` for local development |

Use `--no-docker` to build with a local ESP IDF instead of Docker. Use `-s <SysType>` to select a specific SysType.

## Flashing from a browser

The [Raft Flasher](https://robdobsn.github.io/RaftCore/flash/) (raftjs `apps/flasher`) flashes a build over USB from Chrome or Edge, with no tools installed. Pick the project's `build/<SysType>` folder (or its `flasher_args.json` and `.bin` files), or give the URL of an [ESP Web Tools](https://esphome.github.io/esp-web-tools/) manifest. It writes what `raft flash` writes, where it writes it (from `flasher_args.json`), and:

- shows the app's name, version and build date, and the partition table, and checks each image fits its partition and the build is for the board's chip;
- flashes everything, the firmware only (keeping the file system, as `raft flash --no-fs`), or the file system image only, optionally erasing the flash first;
- checks each image after writing it (MD5), then restarts the board.

Writing the file system image replaces the device's files, among them its [device type file](DeviceManagerSettings#device-type-file) and saved device settings.

## Local development library checkouts

`raft libs` fetches Raft libraries into a `raftdevlibs/` folder at the project root, where the [Raft build system](LocalRaftLibraries) will pick them up in place of the normal GitHub fetch. This is the recommended way to develop or debug a Raft library against a real application.

```bash
raft libs                                    # fetch RaftCore, RaftSysMods, RaftI2C, RaftWebServer at main
raft libs --branch v1.44.1                   # pin to a specific tag
raft libs --libs RaftI2C RaftSysMods         # fetch a subset only
raft libs --account my-fork --libs RaftCore  # fetch from a fork
raft libs --force                            # update existing checkouts even with uncommitted changes
```

Existing repositories are updated with `git fetch --all --tags`, the requested branch/tag/commit is checked out, and a fast-forward pull is attempted for branch refs. The command stops before touching a repo with uncommitted changes unless `--force` is given.

See [Local Raft Development Libraries](LocalRaftLibraries) and the [Library Developer Guide](RaftLibraryDeveloperGuide) for what `raftdevlibs/` does at build time.

## Persistent settings

Several options are remembered between invocations — `-p` serial port, `-b` monitor baud, `-f` flash baud, `-v` vendor ID, and `--no-fs`/`--fs` — saved to `build/raft.info` after a successful run. Specify the option again to override the saved value.

Full documentation including all command options [is available in the RaftCLI README](https://github.com/robdobsn/RaftCLI#raft-cli-command-line-interface).
