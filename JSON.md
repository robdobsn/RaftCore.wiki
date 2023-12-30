> Raft makes extensive use of JSON for configuration and message passing

Raft provides a basic JSON parsing wrapper class called JSONParams and uses JSON extensively for configuration and message passing. Under the hood JSONParams uses jsmn, a small and fast JSON parsing library. Parse results are (optionally) cached by an object of JSONParams type. Very limited capabilities are provided for generating JSON documents - including the conversion of a vector of name+value pairs into a JSON document.

## JSON Paths

A key part of Raft JSON handling is the use of JSON paths. A syntax like simplified XPath is used.
A JSON path is a series of one or more JSON keys separated by forward-slash (/) characters and array elements can be accessed using [].
For example in the following JSON document:

`{ "a":{ "b":{ "c":1234, "d":[5,6,7,8] } } }`

The value 1234 can be accessed using the JSON path "a/b/c"
And the path a/b/d[1] references the 6 in the array called "d"

