# Raft Core

Raft is an opinionated operating environment for the Espressif ESP32 family

Raft helps you build robust and capable ESP32 family applications with advanced features without a lot of hassle.

Raft currently supports: ESP32, ESP32S3 and ESP32C3

Raft:

* Is a framework to build both simple and complex applications with relative ease
* Has modules (called System Modules or SysMods) for many common app requirements like:
    * managing WiFi and BLE networking
    * web-server for files and REST APIs
    * web-socket and MQTT communication
    * JSON-based configuration
    * I2C bus management
* Uses JSON to configure SysMods and hardware interfaces
* Provides consistent RPC and publish/subscribe communications over WiFi (websocket and REST API), BLE and serial interfaces
* Builds on the Arduino setup() and loop() programming convention in a more capable and consistent framework
* Re-uses and builds upon well known technologies like JSON, REST, MQTT, WebServer, REST and I2C

## Quick Start

To get started quickly, install the raft executable from the [https://github.com/robdobsn/RaftCLI](RaftCLI project). The raft CLI (command-line interface) is an executable program which generates all the configuration and build files you need to create a raft application (as well as providing serial monitoring).

```
$> raft new .
```
This creates a new raft app in the current folder - change . to your choice of folder to create the app elsewhere.
You will be asked a series of questions including the name of your app, target chip, etc.

After execution you will have a folder structure like this:

```
├───components
│   └───MySysMod
├───main
└───systypes
    ├───Common
    │   ├───FSImage
    │   └───WebUI
    └───SysTypeMain
```

In a raft application the main app funcitonality is built in the components folder. MySysMod (the name was chosen when using "raft new") contains the application in this example. Inside this folder the file MySysMod.cpp contains this code:

```
void MySysMod::setup()
{
    // Code to setup your app - like Arduino setup()
}

void MySysMod::loop()
{
    // Called frequently - like Arduino loop()
}
```

This should be reasonably familiar to anyone who has programmed an Arduino. However this is no ordinary Arduino program:

- app initialisation including WiFi and Bluetooth Low-Energy connectivity, WebServer, etc are all taken care of
- the setup function has access to a powerful JSON-based configuration system
- REST API endpoints can be registered by any SysMod and there harness sophisticated communications functionlity over WiFi, BLE, ethernet and serial connections
- multiple SysMods can be added to split-up application functionality while providing for inter SysMod communication

## Further Information

[System Modules (SysMods)](System-Modules)

[JSON Handling](JSON)

[Configuration](Configuration)
