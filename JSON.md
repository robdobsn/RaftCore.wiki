> Raft makes extensive use of JSON for configuration and message passing

Raft makes use of JSON for configuration and provides a basic JSON parsing wrapper class called JSONParams. Under the hood JSONParams uses jsmn, a small and fast JSON parsing library. Parse results are (optionally) cached by an object of JSONParams type. No capabilities (beyond string concatenation) are provided for generating JSON strings. A key part of Raft JSON handling is the use of JSON paths.

A JSON path is a series of one or more JSON keys separated by forward-slash (/) characters. For example in the following JSON string:

{ "a":{ "b":{ "c":1234 } } }

The value 1234 can be accessed using the JSON path "a/b/c"
