# Raft

I built Raft for my own projects because, while I like what Arduino has done for embedded programming, it just doesn't go far enough to help with anything more than the simplest embedded applications.

> Raft is asynchronous-first

Connected applications (like IoT devices) need multi-tasking and if the only tool for this is a real-time operating system (RTOS) then app development will be complex (because of the need for synchronisation, etc).

In the world of the web, async programming has become the norm for almost all client-side programming (and some server-side) and this is because async is often lighter-weight and avoids explicit synchronisation.

While Raft can (and does) use FreeRTOS in some areas (and code built with Raft can do so too), the simplest (and often best) option is to use the inherent async (co-operative multitasking) mechanism that is built into Raft. Furthermore, this mechanism uses the loop() function that will be familiar to all Arduino users. 

> Raft is opinionated

When 37 Signals launched the Ruby on Rails web framework they introduced Convention over Configuration (CoC). The idea is that many requirements are common to all apps - so why make the programmer work hard to add and configure functionality that almost every app needs.

Raft takes this concept to embedded programming and "powers-up" your app with things like hardware configuration, robust WiFi management, publish-subscribe message generation based on state change detection, BLE comms, Web Sockets, serial logging, REST APIs, Web Server, I2C bus management without you having to do any extra work. The way these things can be configured is quite flexible but I think the default conventions will please most programmers.

> Impatient to get going?

If you are impatient to get going then the [Quick Start](QuickStart) is for you!

> SysMods enable async programming and modularity

Raft applications are built using modules called [SysMods](SysMods) which are managed by the Raft runtime.

The base functionality of the Raft framework is provided by a set of standard SysMods and developers can add their own to create the their app functionality.

> Simple configuration is a key element of Raft apps

Another key aspect of the Raft framework is the way configuration is handled. Configuration is handled using a JSON document called the [SysType](SysTypes) and each SysMod has its own section in the SysType JSON document. The Raft runtime handles reading this document and provides functions to make it easy to configure a SysMod with pin definitions and any other configuration information that can be handled with JSON objects, arrays, strings, etc.

Raft has many other strong features including: 
- consistent and reliable communications over different interfaces - such as BLE, WiFi sockets & web-sockets 
- easy REST API support with the ability to use these APIs for effectively supporting remote-procedure-calls (RPC) over different interfaces including WiFi, BLE and serial
- Web Server with static file serving, web-socket integration and REST API functionality
- I2C bus with polling, automatic device health detection and stuck-bus handling which makes hot-swapping I2C devices possible

Raft builds on many well known technologies like JSON, REST, MQTT, WebServer, REST and I2C and currently supports ESP32, ESP32S3 and ESP32C3

## Further Information

[SysTypes (System types)](SysTypes)

[SysMods (System modules)](SysMods)

[JSON Handling](JSON)

[Configuration](Configuration)
