# Raft Core
> Raft is an opinionated operating environment for the Espressif ESP32 family

## JSON Handling
Raft makes use of JSON for configuration and provides a basic JSON parsing wrapper class called JSONParams.
Under the hood JSONParams is using jsmn which is a lightwight and fast JSON parsing library.
Parse results are (optionally) cached by an object of JSONParams type.
No capabilities (beyond string concatenation) are provided for generating JSON strings.

## Configuration
Raft makes extensive use of configuration using JSON.
For example, all of the system-modules (which are the top-level modules in a Raft-based application) are configured using JSON.
Raft supports multiple levels of configuration:
* default-level ... a constant (in Flash memory) JSON string which provides the default (fall-back) configuration for all of the system elements in the case where there isn't a more specific configuration override.
* sys-type-level 
* local-mutable-level
