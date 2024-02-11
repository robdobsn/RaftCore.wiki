# Raft Core

Raft is an opinionated operating environment for the Espressif ESP32 family

Raft helps you build robust and capable ESP32 family applications with advanced features without a lot of hassle.

Raft currently supports: ESP32, ESP32S3 and ESP32C3

Raft:

* Is a framework to build both simple and complex applications with relative ease
* Has modules (called System Modules or SysMods) for many common app requirements like networking, BLE support, MQTT, configuration, I2C bus management, etc
* Uses JSON to configure SysMods and hardware interfaces
* Provides consistent RPC and publish/subscribe communications over WiFi (websocket and REST API), BLE and serial interfaces
* Builds on the Arduino setup() and loop() programming convention in a more capable and consistent framework
* Re-uses and builds upon well known technologies like JSON, REST, MQTT, REST and I2C

## Quick Start

To get started quickly, install the raft executable from the latest release folder. This is an executable program which generates all the configuration and build files you need to create a raft application.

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

In a raft application the main app funcitonality is built in the components folder. MySysMod (the name was chosen when using "raft new") contains the application in this example. Inside this folder the MySysMod.cpp looks like this:

```
#include "MySysMod.h"
#include "RaftUtils.h"

MySysMod::MySysMod(const char *pModuleName, RaftJsonIF& sysConfig)
    : RaftSysMod(pModuleName, sysConfig)
{
    // This code is executed when the system module is created
    // ...
}

MySysMod::~MySysMod()
{
    // This code is executed when the system module is destroyed
    // ...
}

void MySysMod::setup()
{
    // Code to setup your app - like Arduino setup()
}

void MySysMod::loop()
{
    // Called frequently - like Arduino loop()
}
```

## Further Information

[System Modules (SysMods)](System-Modules)
[JSON Handling](JSON)
[Configuration](Configuration)
