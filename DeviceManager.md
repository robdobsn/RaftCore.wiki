# DeviceManager SysMod

## Overview
The `DeviceManager` SysMod is responsible for managing devices and buses. It sets up and monitors the status of devices, handles bus communication, and provides an interface for interacting with devices via REST API endpoints. The `DeviceManager` interacts with the system manager (`SysManager`) to register devices and manage data sources. Two distinct kinds of devices are managed:
- **Dynamic Devices** these are generally attached to a physical,  (perhaps wireless, or even notional) bus and detected through some mechanism such that they can dynamically appear and may go offline again.
- **Static Devices** are generally hardware attached in other ways (SPI, GPIO, etc) and are not detected automatically but require the device code itself to instantiate and support them

## Features
- **Device Setup and Management**: Initializes and manages devices based on configuration.
- **Bus Management**: Monitors and handles bus operations and element statuses.
- **REST API Interface**: Provides REST endpoints for interacting with devices.
- **Device Data Change Callbacks**: Supports registering callbacks for device data changes.
- **Status Monitoring**: Continuously monitors the status of devices and buses.

## Lifecycle and runtime behavior

- **setup()**: Initializes buses from the `Buses` configuration section and instantiates configured devices from the `Devices` list.
- **postSetup()**: Registers data sources for publishing (`devjson`, `devbin`), calls `postSetup()` on each device, and registers device data/status callbacks.
- **loop()**: Services the bus system and then calls `loop()` on each online device.

## Device discovery and instantiation

DeviceManager supports two paths for device creation:

- **Statically configured devices**: Devices listed under `Devices` are created using the DeviceFactory, assigned a direct-connection device ID, then `setup()` and `postSetup()` are called. If a device provides a device type record, it is added to the device type records and assigned a type index.
- **Dynamically detected bus devices**: As buses report element status changes, newly identified devices are created as `RaftBusDevice` instances, assigned their bus ID, and brought online. The manager updates online/offline state and registers for device data notifications when a device is first identified.

## Device factory and classes

DeviceManager relies on the DeviceFactory to create devices from the `class` field in each device configuration entry. Device classes register themselves with the factory at startup. When a configuration entry is processed, DeviceManager looks up the class name in the factory and invokes the registered create function.

## Device type records

If a device provides a type record, DeviceManager registers it with the device type records and assigns a type index. The type information is used by the REST API (`/devman/typeinfo`) and by published device data.

## Device names and roles

DeviceManager maintains two per-device maps that are independent of the device type record:

- **Name map** — associates a friendly name (e.g. `IMU1`, `FuelGauge`) with a `RaftDeviceID`. Names can be configured via the `name` field on a `Devices` entry, via a top-level `DeviceNames` map, or assigned at runtime through [`/devman/setname`](DeviceManagerRESTAPI#8-devmansetname).
- **Role map** — associates a role string (default `normal`, or e.g. `system`) with a `RaftDeviceID`. Roles allow callers to distinguish system-infrastructure devices (fuel gauges, RTCs, chargers) from standard published measurement devices. Roles can be configured via the `role` field on a `Devices` entry or assigned at runtime through [`/devman/setrole`](DeviceManagerRESTAPI#9-devmansetrole). The current role is reported by per-device `/devman/typeinfo` requests and by [`/devman/listdevs`](DeviceManagerRESTAPI#10-devmanlistdevs).

A `Devices` entry that omits the `class` field is treated as a **bus-tagging entry** — it does not instantiate a device but instead assigns a `name` and/or `role` to a bus-discovered device identified by its `bus`+`addr`. See [DeviceManager Settings](DeviceManagerSettings) for the full schema.

## Status, events, and named values

- **Named values**: `getNamedValue()` and `getNamedString()` use the form `DeviceName.paramName` to query values on a specific device; `setNamedValue()` and `setNamedString()` route writes the same way.
- **JSON command routing**: `receiveCmdJSON()` expects a JSON body with a `device` field and forwards the command to that device.
- **Device events**: Device status/event callbacks are registered and forwarded to SysManager as `sysevent` messages.

## Device Data Publishing

DeviceManager automatically publishes device data through the StatePublisher system using two topics:
- **devjson**: Human-readable JSON format for device data
- **devbin**: Compact binary format for efficient transmission

For detailed information about the message formats, subscription methods, and integration details, see [Device Data Publishing](DeviceDataPublishing).

Device data publishing uses a state-hash mechanism that combines bus timestamps and per-device state hashes, so publish updates only occur when device data changes.

## Supported Devices

DeviceManager supports various device types. Some devices have dedicated documentation:

- [MotorControl Device](RaftMotorControlOverview) - Multi-axis motor control with REST API and JSON commands

## DeviceManager Settings
When constructed normally (in RaftCoreApp for instance) the DeviceManager is configured using the contents of the SysTypes key `DevMan`. The settings available to configure DeviceManager are described in [Device Manager Settings](DeviceManagerSettings)

## RaftI2C Devices

RaftI2C scans I2C buses to detect devices, including those connected through bus multiplexers. For configuration of the I2C bus itself (pins, frequency, multiplexers, task parameters, etc.) see [I2C Bus](I2CBus).

Scanning uses priority-based address ordering for efficient detection and supports device hot-swapping. For detailed information about the scanning process, priority lists, multiplexer handling, and bus stuck recovery, see [I2C Device Scanning](I2CDeviceScanning).

After devices are detected through scanning, DeviceManager identifies device types, initializes devices, and polls them for data at configured intervals. Device type records define how to identify, initialize, and poll each supported device type.

For detailed information about device type detection, initialization sequences, polling configuration, and data collection, see [I2C Device Identification and Polling](I2CDeviceIdentificationAndPolling).

## DeviceManager REST API
See [Device Manager REST API](DeviceManagerRESTAPI) for full endpoint details and examples.
