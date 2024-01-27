> Raft makes extensive use of JSON for configuration and message passing

Raft provides a basic JSON parsing wrapper class called RaftJson and uses JSON extensively for configuration and message passing. Under the hood RaftJson does JSON parsing on-the-fly and has zero memory overhead. 

RaftJson is almost entirely focused on efficiently extracting values from JSON documents. Only limited capabilities are provided for generating JSON documents - such as conversion of a vector of name+value pairs into a JSON document.

## JSON Paths

A key part of Raft JSON handling is the use of JSON paths. A syntax like simplified XPath is used.
A JSON path is a series of one or more JSON keys separated by forward-slash (/) characters and array elements can be accessed using [].
For example in the following JSON document:

`{ "a":{ "b":{ "c":1234, "d":[5,6,7,8] } } }`

The value 1234 can be accessed using the JSON path "a/b/c"
And the path a/b/d[1] references the 6 in the array called "d"

