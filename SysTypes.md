# SysTypes

> Raft applications enable targeting different hardware iterations, device types and other variations using the SysType mechanism.

SysTypes allow different configurations of Raft applications depending on hardware variations or user choice. When a Raft application is built a SysType must be selected and this determines the system configuration. Subsequently the specific settings in a SysType can be overridden using an API which places amendments in non-volatile storage. SysTypes can also be parameterized at run-time to permit, for instance, small hardware variations between different revisions to be handled without defining an entirely new SysType.  

## SysType Definitions

SysTypes are defined by a set of one or more folders inside the systypes folder at the root of the project. For instance, to target two different variations on an embedded project (for example called "TypeA" and "TypeB"), sub-folders named "TypeA" and "TypeB" can be created under the systypes folder.

The name of the sub-folder defines the name of the SysType. Note that SysType names need to be valid folder names on the OS that you are using.

The [Raft command line interface](RaftCLI) is the best way to generate an initial SysType and then additional SysTypes can be created by duplicating the folder of that SysType (and its contents) and naming the copy according to your desired name for the SysType.

## Common SysType settings

In addition to the folders used to define each SysType, there is a folder called Common inside the systypes folder. SysTypes which share features can use the Common folder to make configuration management simpler. For instance, if the file system contents should be the same for each SysType then this information can be held in the Common folder and the path set in the features.cmake file (see below) set to indicate this.

## Configuration merging (Common + SysType)

The build system **automatically merges** several configuration files from the `Common/` folder with their counterparts in the active SysType folder. This means you can put settings that apply to every variant in `Common/` and only override the ones that differ in the SysType-specific folder. The merge is run by [`scripts/MergeSysTypeConfigs.py`](https://github.com/robdobsn/RaftCore/blob/main/scripts/MergeSysTypeConfigs.py) at the start of every build, and merged outputs are written under `build/<SysType>/raft/`.

| File | How `Common/` and `<SysType>/` are combined |
|---|---|
| `SysTypes.json` | **Shallow merge** at the top-level key level. Top-level keys present in the SysType file replace (do not deep-merge) those from `Common/`. Result: `build/<SysType>/raft/SysTypes.json.merged`. |
| `sdkconfig.defaults` | **Line-by-line merge** keyed on `CONFIG_*` names. SysType lines override Common values for the same key (and any [sdkconfig fragments](#sdkconfig-fragments) sit between the two, and each of Common and the SysType can have a `sdkconfig.<variant>.defaults` for the [build variant](#build-variants)); comments and unrelated lines from both files are preserved. Result: `build/<SysType>/raft/sdkconfig.defaults.merged`. |
| `DevTypes.json` | **Both files are passed through** to `ProcessDevTypeJsonToC.py`, so device type records can be defined in either folder; `Common/DevTypes.json` is processed first, then `<SysType>/DevTypes.json`. |
| `features.cmake` | **Not merged** — the SysType file is `include()`-d by CMake, and a SysType `features.cmake` typically calls `include(...)` on the Common file itself before adding overrides. |
| `partitions.csv` | **Not merged** — the SysType's file is used if present, otherwise the Common one. The chosen file is copied to `build/raft/partitions.csv` so `sdkconfig.defaults` can reference it portably. See [Partitions and Flash Layout](PartitionsAndFlashLayout). |
| `FSImage/` and `WebUI/` | **Not merged** — paths are resolved per-SysType via the `FS_IMAGE_PATH` and `UI_SOURCE_PATH` variables in `features.cmake`. Multiple SysTypes can point at the same Common folder (e.g. `"../Common/FSImage"`) to share content. |

Key consequences:

- **Top-level keys are atomic in `SysTypes.json`.** The merge is a single `dict.update()` — if `Common/SysTypes.json` defines a `"NetMan"` block and a SysType wants to change just `wifiSTAEn`, the SysType file must repeat the *whole* `"NetMan"` block. There is no nested deep merge, and arrays are never element-wise merged.
- **`sdkconfig.defaults` does per-key override.** You can override a single `CONFIG_*` value in a SysType without restating the rest of the file.
- **Anything you put only in `Common/` is automatically inherited.** A SysType with an empty (or absent) `SysTypes.json` will still build using `Common/SysTypes.json` verbatim.
- **Inspect the merged output** at `build/<SysType>/raft/SysTypes.json.merged` and `build/<SysType>/raft/sdkconfig.defaults.merged` if you are unsure which key won.

### What the shallow merge looks like in practice

Suppose `Common/SysTypes.json` contains a fully-populated bus configuration:

```jsonc
{
    "HWDevMan": {
        "Buses": {
            "buslist": [
                { "name": "I2CA", "type": "I2C", "i2cPort": 0, "sdaPin": 21, "sclPin": 22 }
            ]
        }
    }
}
```

To use different pins for a variant, the SysType `SysTypes.json` **must repeat the whole `HWDevMan` block**:

```jsonc
{
    "HWDevMan": {
        "Buses": {
            "buslist": [
                { "name": "I2CA", "type": "I2C", "i2cPort": 0, "sdaPin": 4, "sclPin": 5 }
            ]
        }
    }
}
```

A SysType file that contains only `{"HWDevMan": {"Buses": {"buslist": [{"sdaPin": 4, "sclPin": 5}]}}}` would replace the whole `HWDevMan` value — losing `name`, `type`, `i2cPort` and any other top-level config in `HWDevMan` — and the bus would fail to register.

If a single nested value really does need to vary per device (rather than per variant), prefer **runtime configuration layering** via NVS: see [Configuration](Configuration) and [Advanced RaftJson](RaftJsonAdvanced#nvs-persistence). RaftJson's NVS overrides *are* path-aware, so a single key like `HWDevMan/Buses/buslist[0]/sdaPin` can be persisted without restating the rest of the document.

For the full pipeline, including how the merged files feed into the ESP-IDF build, see [Raft Build Process](RaftBuildProcess#stage-4--raftbootstrapphase2cmake).

## SysType (and Common) folder contents

Each folder for a specific SysType (and the Common folder) contains the following files and folders ...

### SysTypes.json

This file is a JSON document which specifies the configuration for your app.

The general structure of a SysTypes.json file is as follows:

```json
{
    "SystemName": "A name you define",
    "SysManager": {
        ... configuration settings for the SysManager
    },
    "SysModA" : {
        ... configuration for SysModA
    },
    "SysModB" : {
        ... configuration for SysModB
    }
}
```

SysManager settings are described in [Raft SysManager and SysManager Settings](RaftSysManagerSettings)

SysModA and SysModB are names that are defined when SysMods are registered in the startup code for the app. The name may be the same as the name of the SysMod class but also may be different to allow multiple instances of a SysMod, for instance.

The settings available to configure specific SysMods are described in [Raft SysMods and SysMod Settings](RaftSysModSettings) 

For example, a newly created app might have the following SysType.json contents (note that this is a shortened version of the file for illustration only):

```json
{
    "SystemName": "MySystem",
    "Manufacturer": "MyCompany",
    "SysManager": {
        "monitorPeriodMs":10000,
        "slowSysModMs": 50
    },
    "NetMan": {
        "wifiSTAEn": 1,
        "NTPServer": "pool.ntp.org",
        "logLevel": "D"
    },
    "SerialConsole": {
        "enable": 1
    },
    "WebServer": {
        "enable": 1,
        "webServerPort": 80,
        "stdRespHeaders": [
            "Access-Control-Allow-Origin: *"
        ],
        "apiPrefix": "api/",
    },
    "Publish": {
        "enable": 1
    },
    "MainAppSysMod": {
        "exampleGroup": {
            "exampleKey": "Welcome to Raft!"
        }
    }
}

```

Most of the top-level keys refer to the names of SysMods which they configure. For instance the "NetMan" key defines information to configure the network manager (NetMan) SysMod.

The user defined SysMod "MainAppSysMod" is configured using the information referred to by the last key in this object.

To add configuration settings simply add JSON key:value pairs to the "MainAppSysMod" object as you would normally do in a JSON document. 

When inside the C++ source code for the setup() function in the MainAppSysMod class, you can use the functions specified in [RaftJson](JSON) to access these values.

### sdkconfig.defaults

sdkconfig is a file used by the ESP IDF to configure a project. The conventional way to use the ESP IDF is to run a utility called menuconfig but this is unnecessary for a Raft application. Instead an sdkconfig.defaults file is used to specify deviations from the normal default values used to generate an sdkconfig file.

For example, an sdkconfig.defaults file generated by the raft cli new function might look something like this:

```toml
# Define configuration
# Remove/repace these comments to set level to debug/info

# Default log level
CONFIG_LOG_DEFAULT_LEVEL_DEBUG=n

# Serial Baud-Rate
CONFIG_ESP_CONSOLE_UART_BAUDRATE=115200

# Flash size
CONFIG_ESPTOOLPY_FLASHSIZE_4MB=y

# Partition Table
CONFIG_PARTITION_TABLE_CUSTOM=y
CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="build/raft/partitions.csv"

# Ethernet
CONFIG_ETH_USE_ESP32_EMAC=n
CONFIG_ETH_USE_OPENETH=n
CONFIG_ETH_USE_SPI_ETHERNET=n

# Common ESP-related
CONFIG_ESP_MAIN_TASK_STACK_SIZE=10000

# FreeRTOS
CONFIG_FREERTOS_HZ=1000

# SPIRAM
CONFIG_SPIRAM=n
```

So, for instance, to change the flash-size for the device you are using you would need to remove the CONFIG_ESPTOOLPY_FLASHSIZE_4MB and insert, for example, CONFIG_ESPTOOLPY_FLASHSIZE_8MB

For more details on the settings in sdkconfig files [see the ESP IDF documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/kconfig.html)

#### sdkconfig fragments

Settings for a purpose can be selected in `features.cmake` from RaftCore's `sdkconfig-fragments` folder instead of being copied into `sdkconfig.defaults` (RaftCore versions after 1.64.0):

```cmake
set(RAFT_SDKCONFIG_FRAGMENTS wifi-fast-connect deep-sleep-fast-wake)
```

`wifi-fast-connect` shortens DHCP on each WiFi connection (use with NetMan [fast reconnect](RaftNetworkManagerSettings#fast-reconnect-wifistafastreconnect)) and `deep-sleep-fast-wake` shortens the boot after a wake from deep sleep. An entry can also be a path (relative to the project folder) to the project's own fragment. Fragments are applied after `Common/sdkconfig.defaults` and before the SysType's `sdkconfig.defaults`, so the SysType can override them. See [Raft Build Process](RaftBuildProcess#sdkconfig-fragments).

#### Build variants

`raft build` builds the `dev` variant unless `--release` (or `--variant <name>`) is given. For a variant, `Common/sdkconfig.<variant>.defaults` is applied after `Common/sdkconfig.defaults` and `<SysType>/sdkconfig.<variant>.defaults` after the SysType's `sdkconfig.defaults`. Both are optional. For example a SysType can keep its console on USB Serial/JTAG in `sdkconfig.defaults` (what is shipped) and move it to UART0 in `sdkconfig.dev.defaults` for development. See [Raft Build Process](RaftBuildProcess#build-variants). (RaftCore versions after 1.67.0)

### partitions.csv

This is a standard file in an ESP IDF project. It defines the layout of the flash memory used to store persistent information including program binaries, file systems and non-volatile settings.

For more information on partitions.csv [see the ESP IDF documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/partition-tables.html?highlight=partitions%20csv)

### features.cmake

The `features.cmake` file in a SysType folder is **included by CMake** (via `include()`), not text-merged. Most SysTypes start with a one-liner that pulls in the Common file and then add or override variables:

```cmake
# systypes/MyVariant/features.cmake
include(${CMAKE_CURRENT_LIST_DIR}/../Common/features.cmake)

# Variant-specific overrides go here
set(IDF_TARGET "esp32s3")
add_compile_definitions(VARIANT_HAS_OLED=1)
```

Individual settings can be promoted from `Common/features.cmake` into the SysType `features.cmake` simply by re-`set()`ing them after the `include()` line.

The Common folder features.cmake may look like this:

```toml
# Set the target Espressif chip
set(IDF_TARGET "esp32")

# System version
add_compile_definitions(SYSTEM_VERSION="1.0.0")

# Raft components
set(RAFT_COMPONENTS
    RaftSysMods@main
    RaftWebServer@main
    RaftI2C@main
)

# File system
set(FS_TYPE "littlefs")
set(FS_IMAGE_PATH "../Common/FSImage")
```

These settings are processed by the ESP IDF CMake build system (which is extended by the Raft build system).

Many of these settings are self-explanatory and can be changed to alter the build process.

Note that IDF_TARGET values are lower-case so esp32, esp32s3 and esp32c3 are valid values.

Raft components are added by the RAFT_COMPONENTS build variable. A specific version of a Raft component can be specified by placing a tag after the @ symbol in each line. For instance to specify the v1.5.9 release of the RaftSysMods component, the following could be used:

```toml
# Raft components
set(RAFT_COMPONENTS
    RaftSysMods@v1.5.9
    RaftWebServer@main
    RaftI2C@main
)
```

#### Leaving out DeviceManager

A project with no devices (no I2C or other buses, no static devices) can leave out [DeviceManager](DeviceManager) to save flash:

```cmake
set(RAFT_DEVICE_MANAGER OFF)
```

`DeviceManager` is then not created: `getDeviceManager()` returns `nullptr`, the `devman/*` endpoints and the `devjson`/`devbin` topics are absent, and the linker drops the device code. In a minimal `RaftCoreApp` project this saves about 109 KB of flash (1,007 KB to 898 KB on an ESP32-S3); in a project that also uses libraries referring to devices (e.g. RaftROS) the saving is smaller (61 KB on the RaftROS FeatherS3 example). The default is `ON`. The build warns if it is `OFF` while a device library (RaftI2C, RaftMotorControl) is in `RAFT_COMPONENTS`, as that library's devices won't be set up.

Runtime decoding of device type records with no compiled decoder (see [Device Type Record Format](DeviceTypeRecordFormat#runtime-decoding)) is included by default. A board with little flash whose device data is only decoded by its subscribers (raftjs, the WebUI, host ROS) can leave it out:

```cmake
set(RAFT_RUNTIME_DECODE OFF)
```

This saves about 17 KB of flash (Axiom018, ESP32-S3). Records from a device type file then have no on-device decoder (DataLogger, RaftROS and named values don't decode them). `RAFT_RUNTIME_DECODE_CODE` (`ON` to include, needs `RAFT_RUNTIME_DECODE`) adds the code interpreter, for type file records with custom decode code (`resp.c`) or init code (`initCode`): about 23 KB more.

### FSImage (file system image)

The FSImage folder contains file to place on the file system of the device (assuming there is one). If a WebUI is specified then files will be added to a temporary copy of this folder before flashing to the device.

Simply copy files you want on the file system into this folder.

Note that littlefs (the default file system for raft) supports folders.

For details of the file system itself (LittleFS vs SPIFFS, SD support, runtime API) see [File System](FileSystem).

### DeviceTypeSources.json (optional)

Selects the device type records compiled into the firmware - from RaftCore's records and from folders in the project - with per-record policies. See [Selecting Device Types](DeviceTypeSources).

### DevTypes.json (optional)

Used to declare custom I²C device type records that should be compiled into the firmware in addition to those shipped with [RaftI2C](https://github.com/robdobsn/RaftI2C). The file is auto-discovered: if `Common/DevTypes.json` exists it is processed first, then `<SysType>/DevTypes.json` if present. Both contribute records to the generated `DeviceTypeRecords_generated.h` and `DevicePollRecords_generated.h`. See [Adding an I2C Device Type](AddingAnI2CDeviceType) and [Device Type Record Format](DeviceTypeRecordFormat).

### WebUI

This folder is used for the web user-interface. Currently the build system assumes that npm install followed by npm run build will be used to build the web UI. This has been used successfully for web UIs built using react and packaged using [parcel](https://parceljs.org/) (which has quite a low output file-size).

For a detailed description of how the build system processes SysType folders, merges Common and SysType-specific files, and generates the file system image, see [Raft Build Process](RaftBuildProcess) and [WebUI Build Pipeline](WebUIBuildPipeline).

To enable this build process, uncomment lines at the bottom of the features.cmake file in the systypes/Common folder ...

```toml

... rest of features.cmake file ...

# Web UI

# This assumes an app is built using npm run build
# it also assumes that the web app is built into a folder called "dist" in the UI_SOURCE_PATH
set(UI_SOURCE_PATH "../Common/WebUI")

# Uncomment the following line if you do NOT want to gzip the web UI
# set(WEB_UI_GEN_FLAGS ${WEB_UI_GEN_FLAGS} --nogzip)

# Uncomment the following line to include a source map for the web UI - this will increase the size of the web UI
# set(WEB_UI_GEN_FLAGS ${WEB_UI_GEN_FLAGS} --incmap)
```

## See also

- [Top-Level SysType Configuration](TopLevelSysTypeConfig) — keys at the root of `SysTypes.json`.
- [Raft Build Process](RaftBuildProcess) — full pipeline including the merge stages.
- [WebUI Build Pipeline](WebUIBuildPipeline) — what `UI_SOURCE_PATH` and `FS_IMAGE_PATH` drive.
- [File System](FileSystem) — runtime view of `FSImage/` content and the `local`/`sd` mounts.
- [Partitions and Flash Layout](PartitionsAndFlashLayout) — `partitions.csv` rules and OTA layout.
- [Configuration](Configuration) — how the merged `SysTypes.json` is layered with NVS and runtime overrides at run time.
