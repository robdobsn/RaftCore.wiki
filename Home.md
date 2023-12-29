# Raft Core
> Raft is an opinionated operating environment for the Espressif ESP32 family

## JSON Handling
Raft makes use of JSON for configuration and provides a basic JSON parsing wrapper class called JSONParams.
Under the hood JSONParams uses jsmn, a small and fast JSON parsing library.
Parse results are (optionally) cached by an object of JSONParams type.
No capabilities (beyond string concatenation) are provided for generating JSON strings.
A key part of Raft JSON handling is the use of JSON paths.

A JSON path is a series of one or more JSON keys separated by forward-slash (/) characters.
For example in the following JSON string:

```{``
  ``"a":{``
    ``"b":{``
      ``"c":1234``
    ``}``
  ``}``
``}```

The value 1234 can be accessed using the JSON path "a/b/c"

## Configuration
Raft makes extensive use of configuration using JSON.
For example, all of the system-modules (which are the top-level modules in a Raft-based application) are configured using JSON.
Raft supports multiple levels of configuration:
* default-level ... a constant (in Flash memory) JSON string which provides the default (fall-back) configuration for all of the system elements in the case where there isn't a more specific configuration override.
* sys-type-level ... a JSON string which may completely define the system configuration (i.e. entirely override the default-level configuration) or may only override a small part of it or none at all.
* local-mutable-level ... a JSON string which overrides a small part of the system configuration and is localised to a specific system-module.
The mechanism for 
