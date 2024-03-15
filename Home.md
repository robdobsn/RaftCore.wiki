# Raft

Raft is an opinionated app framework for the Espressif ESP32 family. It helps you build robust and capable ESP32 family applications with advanced features but without a lot of hassle.

If you are impatient to get going then the [Quick Start](QuickStart) is for you!

Raft builds on the Arduino setup() and loop() programming convention. To this basic idea Raft adds the ability to have multiple modules each with their own setup() and asynchronous loop() functions. This creates the basis for a capable, consistent and extensible framework.

A raft application is built using these modules, which are called [SysMods](SysMods), and are all managed by the raft runtime.

Developers add their own SysMods to create the required functionality and can selectively use existing SysMods from a library which includes WiFi/ethernet management, Bluetooth Low Energy (BLE) support, MQTT, Serial comms, Logging, OTA update, publish-subscribe mechanism, etc.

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
