# Adding REST API Endpoints from a SysMod

> This page is a **how-to** for SysMod authors adding REST endpoints. For a list of endpoints already provided by Raft and its SysMods see [Raft Full API List](RaftFullAPIList).

This document describes how to add REST API endpoints from a user SysMod (System Module) in the Raft framework. The REST API system provides a unified interface for handling commands that can be received over multiple communication channels.

## Table of Contents

1. [Overview](#overview)
2. [Adding REST API Endpoints](#adding-rest-api-endpoints)
3. [Communication Channels](#communication-channels)
4. [API Handler Methods](#api-handler-methods)
5. [Parsing Request Arguments](#parsing-request-arguments)
6. [Creating Responses](#creating-responses)
7. [Advanced Endpoint Types](#advanced-endpoint-types)
8. [Complete Example](#complete-example)
9. [API Reference](#api-reference)

---

## Overview

The Raft framework implements a REST-like API system that allows System Modules (SysMods) to expose endpoints for control and configuration. Unlike traditional REST APIs that are solely HTTP-based, Raft's API endpoints are **transport-agnostic** and can be reached through multiple communication channels.

### Key Concepts

- **RestAPIEndpointManager**: Central manager that routes API requests to registered endpoint handlers
- **RaftSysMod**: Base class for system modules that can register API endpoints
- **ProtocolExchange**: Routes messages from various communication channels to the API endpoint manager
- **APISourceInfo**: Contains information about the source of an API request (e.g., which channel it came from)

---

## Adding REST API Endpoints

### Step 1: Override `addRestAPIEndpoints()`

In your SysMod class derived from `RaftSysMod`, override the `addRestAPIEndpoints()` method:

```cpp
#include "RaftSysMod.h"
#include "RestAPIEndpointManager.h"

class MySysMod : public RaftSysMod
{
public:
    MySysMod(const char* pModuleName, RaftJsonIF& sysConfig)
        : RaftSysMod(pModuleName, sysConfig)
    {
    }

protected:
    // Override to register API endpoints
    virtual void addRestAPIEndpoints(RestAPIEndpointManager& endpointManager) override
    {
        // Register endpoints here
    }
};
```

### Step 2: Register Endpoints

Use `endpointManager.addEndpoint()` to register your API endpoints:

```cpp
void MySysMod::addRestAPIEndpoints(RestAPIEndpointManager& endpointManager)
{
    // Basic GET endpoint
    endpointManager.addEndpoint(
        "myapi",                                    // Endpoint name (URL path segment)
        RestAPIEndpoint::ENDPOINT_CALLBACK,         // Endpoint type
        RestAPIEndpoint::ENDPOINT_GET,              // HTTP method (GET, POST, PUT, DELETE)
        std::bind(&MySysMod::apiHandler, this,      // Callback function
                  std::placeholders::_1, 
                  std::placeholders::_2, 
                  std::placeholders::_3),
        "Description of what this endpoint does"    // Help text
    );
}
```

### Endpoint Parameters

The `addEndpoint()` method accepts the following parameters:

| Parameter | Type | Description |
|-----------|------|-------------|
| `pEndpointStr` | `const char*` | The endpoint name (first path segment) |
| `endpointType` | `EndpointType` | Usually `ENDPOINT_CALLBACK` |
| `endpointMethod` | `EndpointMethod` | `ENDPOINT_GET`, `ENDPOINT_POST`, `ENDPOINT_PUT`, `ENDPOINT_DELETE` |
| `callbackMain` | `RestAPIFunction` | Main callback for handling requests |
| `pDescription` | `const char*` | Description string (for documentation/help) |
| `pContentType` | `const char*` | Optional content type (default: `application/json`) |
| `pContentEncoding` | `const char*` | Optional content encoding |
| `cacheControl` | `EndpointCache_t` | `ENDPOINT_CACHE_NEVER` or `ENDPOINT_CACHE_ALWAYS` |
| `pExtraHeaders` | `const char*` | Optional extra HTTP headers |
| `callbackBody` | `RestAPIFnBody` | Optional callback for handling request body data |
| `callbackChunk` | `RestAPIFnChunk` | Optional callback for handling chunked/streamed data |
| `callbackIsReady` | `RestAPIFnIsReady` | Optional callback to check if endpoint is ready |

---

## Communication Channels

One of the key features of Raft's API system is that endpoints registered with `RestAPIEndpointManager` can be accessed through **multiple communication channels**, not just HTTP. This allows the same command to work regardless of how it's delivered to the device.

### Supported Channels

| Channel | Description | Example Use Case |
|---------|-------------|------------------|
| **HTTP/HTTPS** | Via RaftWebServer over WiFi | Browser-based control, mobile apps |
| **BLE (Bluetooth Low Energy)** | Via BLEManager | Mobile app communication without WiFi |
| **Serial Console** | Via SerialConsole | USB debugging, command-line interface |
| **Command Serial** | Via CommandSerial | External microcontrollers, UART bridges |
| **WebSocket** | Via RaftWebServer WebSocket handler | Real-time bidirectional communication |

### How It Works

The `ProtocolExchange` SysMod acts as a central hub for routing API requests:

1. Messages arrive on a communication channel (HTTP, BLE, Serial, etc.)
2. The channel decodes the message using the appropriate protocol codec (e.g., RICSerial, RICREST)
3. `ProtocolExchange` extracts the API request string from the message
4. The request is passed to `RestAPIEndpointManager::handleApiRequest()`
5. The matching endpoint handler is called with the request
6. The response is sent back through the same channel

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│ RaftWebServer│   │ BLEManager  │   │SerialConsole│   │CommandSerial│
└──────┬──────┘   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
       │                 │                 │                 │
       ▼                 ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    CommsChannelManager                              │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      ProtocolExchange                               │
│   - Decodes protocol-specific messages (RICSerial, RICREST, etc.)   │
│   - Extracts API request strings                                    │
│   - Routes to RestAPIEndpointManager                                │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    RestAPIEndpointManager                           │
│   - Matches request to registered endpoints                         │
│   - Calls endpoint handler callbacks                                │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                Your SysMod's API Handler Method                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Channel-Agnostic Responses

Because endpoints are channel-agnostic, your API handlers should:
- Not assume any specific transport mechanism
- Return JSON responses (the standard format for all channels)
- Use the `sourceInfo.channelID` if you need to identify or respond to specific channels

### Activity tracking

`RestAPIEndpointManager` records every call to an endpoint's main callback, whichever transport makes it, so a SysMod can tell when the API was last used (RaftCore after 1.65.0). `getLastApiCallMs(isValid)` gives the time as `millis()` (`isValid` is false until the first call since boot) and `getApiCallCount()` the number of calls. SysManager's [`ApiIdleSecs`](RaftSysManager#double-getnamedvalueconst-char-sysmodname-const-char-valuename-bool-isvalid) gives the seconds since the last call.

A call to any endpoint counts, including status endpoints, so a client that polls keeps this at about zero.

---

## API Handler Methods

### Callback Signature

The main API handler callback has this signature:

```cpp
RaftRetCode apiHandler(const String& reqStr, String& respStr, const APISourceInfo& sourceInfo);
```

**Parameters:**

| Parameter | Type | Direction | Description |
|-----------|------|-----------|-------------|
| `reqStr` | `const String&` | Input | The full request string (e.g., `"myapi/subcmd/param1?name=value"`) |
| `respStr` | `String&` | Output | The response string to be filled with JSON response |
| `sourceInfo` | `const APISourceInfo&` | Input | Information about the request source |

**Return Value:**

Return a `RaftRetCode` value:

| Return Code | Meaning |
|-------------|---------|
| `RAFT_OK` | Success |
| `RAFT_INVALID_DATA` | Invalid parameters or request |
| `RAFT_NOT_IMPLEMENTED` | Feature not implemented |
| `RAFT_OTHER_FAILURE` | General failure |
| `RAFT_RESP_DEFERRED` | The response has been deferred with `deferResponse()` and will be sent later (see [Deferred Responses](#deferred-responses-long-running-requests)) |

Apart from `RAFT_RESP_DEFERRED`, the transport sends whatever is in `respStr` (which may be an error response) whatever the return code. Always fill `respStr`: over RICREST an empty response isn't sent at all, so the client only sees a timeout.

### APISourceInfo Structure

The `APISourceInfo` structure provides information about where the request originated:

```cpp
class APISourceInfo
{
public:
    APISourceInfo(uint32_t channelID)
    {
        this->channelID = channelID;
    }
    uint32_t channelID;         // channel the request arrived on
    uint32_t msgProtocol = 0;   // protocol and number of a numbered message (e.g. RICSerial), to match a deferred reply
    uint32_t msgNum = 0;
    bool canDefer = false;      // the transport can deliver a reply after the handler returns (see Deferred Responses)
    uint32_t deferToken = 0;    // identifies the request for a deferred reply (non-zero when canDefer)
};
```

The `channelID` identifies which communication channel the request came from. This can be useful for:
- Logging and debugging
- Implementing channel-specific behavior
- Sending responses on specific channels

---

## Parsing Request Arguments

### Request String Format

Request strings follow a URL-like format:

```
endpoint/subcommand/param1/param2?query_name1=value1&query_name2=value2
```

For example:
- `myapi/status` - Get status
- `myapi/setvalue/123` - Set value to 123
- `myapi/config?timeout=1000&enable=true` - Set config with query parameters

### Method 1: Using `getNthArgStr()` (Simple Path Arguments)

For extracting path segments by position:

```cpp
RaftRetCode MySysMod::apiHandler(const String& reqStr, String& respStr, const APISourceInfo& sourceInfo)
{
    // reqStr = "myapi/subcommand/value123?param=xyz"
    
    // Get path segments (0-indexed, argument 0 is the endpoint name)
    String endpointName = RestAPIEndpointManager::getNthArgStr(reqStr.c_str(), 0);  // "myapi"
    String subCommand = RestAPIEndpointManager::getNthArgStr(reqStr.c_str(), 1);    // "subcommand"
    String value = RestAPIEndpointManager::getNthArgStr(reqStr.c_str(), 2);         // "value123"
    
    // Process the command...
    return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true);
}
```

### Method 2: Using `getParamsAndNameValues()` (Path + Query Parameters)

For extracting both path segments and query parameters:

```cpp
RaftRetCode MySysMod::apiHandler(const String& reqStr, String& respStr, const APISourceInfo& sourceInfo)
{
    // reqStr = "myapi/command?timeout=1000&enable=true"
    
    // Parse request
    std::vector<String> params;                      // Path segments
    std::vector<RaftJson::NameValuePair> nameValues; // Query parameters
    RestAPIEndpointManager::getParamsAndNameValues(reqStr.c_str(), params, nameValues);
    
    // Access path segments
    if (params.size() < 2)
    {
        return Raft::setJsonErrorResult(reqStr.c_str(), respStr, "notEnoughParams");
    }
    
    String endpointName = params[0];  // "myapi"
    String command = params[1];       // "command"
    
    // Convert query parameters to JSON for easy access
    RaftJson queryJson = RaftJson::getJSONFromNVPairs(nameValues, true);
    
    // Access query parameters
    int timeout = queryJson.getLong("timeout", 0);       // 1000
    bool enable = queryJson.getBool("enable", false);    // true
    
    // Process the command...
    return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true);
}
```

### Method 3: Using `getJSONFromRESTRequest()` (Structured JSON)

For getting a fully structured JSON representation:

```cpp
RaftRetCode MySysMod::apiHandler(const String& reqStr, String& respStr, const APISourceInfo& sourceInfo)
{
    // Get complete JSON with path and params
    // Result: {"path":["myapi","command"],"params":{"timeout":1000,"enable":true}}
    RaftJson requestJson = RestAPIEndpointManager::getJSONFromRESTRequest(
        reqStr.c_str(), 
        RestAPIEndpointManager::PATH_AND_PARAMS
    );
    
    // Access components
    String command = requestJson.getString("path[1]", "");
    int timeout = requestJson.getLong("params/timeout", 0);
    
    // Process the command...
    return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true);
}
```

### Utility Methods Summary

| Method | Purpose | Example |
|--------|---------|---------|
| `getNthArgStr(reqStr, n)` | Get nth path segment | Path: `/api/cmd/value` → `getNthArgStr(s, 1)` returns `"cmd"` |
| `getParamsAndNameValues(reqStr, params, nvPairs)` | Parse path and query params | Full parsing into vectors |
| `getJSONFromRESTRequest(reqStr, elements)` | Get JSON representation | Returns RaftJson with path array and params object |
| `getNumArgs(reqStr)` | Count path segments | Returns number of `/`-separated segments |
| `removeFirstArgStr(reqStr)` | Remove first path segment | For delegating to sub-handlers |

---

## Creating Responses

### Standard Response Format

Raft uses a consistent JSON response format:

```json
{
    "req": "original_request_string",
    "rslt": "ok",              // or "fail"
    "error": "error message",  // Optional, on failure
    // ... additional fields
}
```

### Response Helper Functions

The `Raft` namespace provides helper functions for creating properly formatted responses:

#### `Raft::setJsonBoolResult()` - Simple Success/Failure

```cpp
// Simple success
return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true);
// Response: {"req":"myapi/cmd","rslt":"ok"}

// Simple failure  
return Raft::setJsonBoolResult(reqStr.c_str(), respStr, false);
// Response: {"req":"myapi/cmd","rslt":"fail"}

// Success with additional data
return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true, 
    R"("value":42,"name":"test")");
// Response: {"req":"myapi/cmd","value":42,"name":"test","rslt":"ok"}
```

**Signature:**
```cpp
RaftRetCode Raft::setJsonBoolResult(
    const char* req,          // Original request string
    String& resp,             // Output response string
    bool rslt,                // Success (true) or failure (false)
    const char* otherJson = nullptr  // Optional additional JSON fields
);
```

#### `Raft::setJsonErrorResult()` - Error with Message

```cpp
return Raft::setJsonErrorResult(reqStr.c_str(), respStr, "invalidParameter");
// Response: {"req":"myapi/cmd","rslt":"fail","error":"invalidParameter"}

// With additional data
return Raft::setJsonErrorResult(reqStr.c_str(), respStr, "deviceNotFound",
    R"("deviceId":"ABC123")");
// Response: {"req":"myapi/cmd","deviceId":"ABC123","rslt":"fail","error":"deviceNotFound"}
```

**Signature:**
```cpp
RaftRetCode Raft::setJsonErrorResult(
    const char* req,                  // Original request string
    String& resp,                     // Output response string
    const char* errorMsg,             // Error message
    const char* otherJson = nullptr,  // Optional additional JSON fields
    RaftRetCode retCode = RAFT_OTHER_FAILURE  // Return code
);
```

#### `Raft::setJsonResult()` - Full Control

```cpp
// Full control over response
return Raft::setJsonResult(reqStr.c_str(), respStr, true, nullptr, 
    R"("status":"running","count":5)");
// Response: {"req":"myapi/cmd","status":"running","count":5,"rslt":"ok"}

// Error with message and additional data
return Raft::setJsonResult(reqStr.c_str(), respStr, false, "timeout",
    R"("elapsedMs":5000)");
// Response: {"req":"myapi/cmd","elapsedMs":5000,"rslt":"fail","error":"timeout"}
```

**Signature:**
```cpp
RaftRetCode Raft::setJsonResult(
    const char* pReq,                 // Original request string
    String& resp,                     // Output response string
    bool rslt,                        // Success or failure
    const char* errorMsg = nullptr,   // Optional error message
    const char* otherJson = nullptr   // Optional additional JSON fields
);
```

### Custom Response Formatting

For complex responses, you can build the JSON string directly:

```cpp
RaftRetCode MySysMod::apiGetDevices(const String& reqStr, String& respStr, const APISourceInfo& sourceInfo)
{
    // Build a custom response
    char jsonBuffer[512];
    snprintf(jsonBuffer, sizeof(jsonBuffer),
        R"({"req":"%s","rslt":"ok","devices":[{"id":1,"name":"Sensor1"},{"id":2,"name":"Sensor2"}],"count":2})",
        reqStr.c_str()
    );
    respStr = jsonBuffer;
    return RAFT_OK;
}
```

---

## Advanced Endpoint Types

### POST Endpoints with Body Data

For endpoints that receive body data (e.g., file uploads, JSON payloads):

```cpp
void MySysMod::addRestAPIEndpoints(RestAPIEndpointManager& endpointManager)
{
    endpointManager.addEndpoint(
        "upload",
        RestAPIEndpoint::ENDPOINT_CALLBACK,
        RestAPIEndpoint::ENDPOINT_POST,
        std::bind(&MySysMod::apiUpload, this, 
                  std::placeholders::_1, std::placeholders::_2, std::placeholders::_3),
        "Upload data",
        "application/json",  // Content type expected
        NULL,                // Content encoding
        RestAPIEndpoint::ENDPOINT_CACHE_NEVER,
        NULL,                // Extra headers
        std::bind(&MySysMod::apiUploadBody, this,  // Body callback
                  std::placeholders::_1, std::placeholders::_2, 
                  std::placeholders::_3, std::placeholders::_4,
                  std::placeholders::_5, std::placeholders::_6),
        NULL                 // Chunk callback
    );
}

RaftRetCode MySysMod::apiUpload(const String& reqStr, String& respStr, 
                                 const APISourceInfo& sourceInfo)
{
    // Called when the request is complete
    return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true);
}

RaftRetCode MySysMod::apiUploadBody(const String& reqStr, const uint8_t* pData, 
                                     size_t len, size_t index, size_t total,
                                     const APISourceInfo& sourceInfo)
{
    // Called for each chunk of body data
    // pData: Pointer to data chunk
    // len: Length of this chunk
    // index: Offset in the total data
    // total: Total expected data length
    
    // Process data chunk...
    return RAFT_OK;
}
```

### Chunked/Streaming Endpoints

For endpoints that handle file streaming:

```cpp
void MySysMod::addRestAPIEndpoints(RestAPIEndpointManager& endpointManager)
{
    endpointManager.addEndpoint(
        "fileupload",
        RestAPIEndpoint::ENDPOINT_CALLBACK,
        RestAPIEndpoint::ENDPOINT_POST,
        std::bind(&MySysMod::apiFileUpload, this,
                  std::placeholders::_1, std::placeholders::_2, std::placeholders::_3),
        "File upload endpoint",
        NULL, NULL,
        RestAPIEndpoint::ENDPOINT_CACHE_NEVER,
        NULL,
        NULL,  // Body callback (not used)
        std::bind(&MySysMod::apiFileUploadChunk, this,  // Chunk callback
                  std::placeholders::_1, std::placeholders::_2, std::placeholders::_3)
    );
}

RaftRetCode MySysMod::apiFileUploadChunk(const String& reqStr, 
                                          FileStreamBlock& fileStreamBlock,
                                          const APISourceInfo& sourceInfo)
{
    // Handle file stream block
    // fileStreamBlock contains file data chunks, filename, etc.
    return RAFT_OK;
}
```

### Ready Check Callback

For endpoints that may need to signal when they're not ready to accept requests:

```cpp
endpointManager.addEndpoint(
    "slowapi",
    RestAPIEndpoint::ENDPOINT_CALLBACK,
    RestAPIEndpoint::ENDPOINT_GET,
    std::bind(&MySysMod::apiSlow, this, 
              std::placeholders::_1, std::placeholders::_2, std::placeholders::_3),
    "Endpoint that may not always be ready",
    NULL, NULL,
    RestAPIEndpoint::ENDPOINT_CACHE_NEVER,
    NULL,
    NULL,  // Body callback
    NULL,  // Chunk callback
    std::bind(&MySysMod::apiSlowIsReady, this, std::placeholders::_1)  // Ready check
);

bool MySysMod::apiSlowIsReady(const APISourceInfo& sourceInfo)
{
    // Return false if not ready to handle requests
    return _isInitialized && !_isBusy;
}
```

### Deferred Responses (Long-Running Requests)

A handler must not hold up the main loop (keep each call to well under 10 ms). A request that takes longer - a bus transaction, a check of a large file, reading or writing files, waiting for a device - can **defer** its reply: the handler returns at once, the work is done a step at a time (from `loop()`), in a task, or on the [file system worker](FileSystem), and the reply is sent when it is ready. `devman/cmdraw`, `devman/cmdjson`, `devman/reinit`, `devman/typefile/check` and `/apply`, the DataLogger's `start` and `stop`, the [FileManager](RaftFileManagerSysMod)'s file reads, lists, deletes and hashes (done on the file system worker) and the reply to an HTTP `fileupload` (sent once the file is written), and `ESPOTAUpdate`'s reply to a firmware upload do this.

```cpp
RaftRetCode MySysMod::apiSlow(const String& reqStr, String& respStr, const APISourceInfo& sourceInfo)
{
    // Defer if the transport can take a later reply (otherwise do the work now, or reply that it has started)
    RestAPIEndpointManager* pEndpointManager = getRestAPIEndpointManager();
    if (sourceInfo.canDefer && pEndpointManager &&
            (pEndpointManager->deferResponse(reqStr.c_str(), sourceInfo, 5000) == RAFT_RESP_DEFERRED))
    {
        _jobDeferToken = sourceInfo.deferToken;
        _jobReqStr = reqStr;
        startJob();                         // advanced from loop()
        return RAFT_RESP_DEFERRED;
    }
    return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true, "\"state\":\"started\"");
}

void MySysMod::loop()
{
    if (jobRunning() && serviceJob())       // a step at a time; true when done
    {
        String respStr;
        Raft::setJsonBoolResult(_jobReqStr.c_str(), respStr, jobOk());
        getRestAPIEndpointManager()->completeDeferred(_jobDeferToken, respStr);
    }
}
```

- **Which transports can defer:** HTTP (the web server - GET requests, and POST and other requests once the whole request body has been received), commands typed on the serial console, the remote logger, command files, and RICREST over any channel - serial, BLE, WebSocket - for a numbered message (message number 0 can't). Always check `sourceInfo.canDefer`, and handle `deferResponse()` failing (it does if 16 replies are already pending, or the request was already deferred): then the handler must reply before returning.
- **Timeout:** `deferResponse()`'s `timeoutMs` (default 1 s, at most 60 s) is how long to wait for `completeDeferred()`. After that the reply is `{"req":...,"rslt":"fail","error":"timeout"}` (and the optional timeout function is called); a later `completeDeferred()` is ignored. The web server keeps the connection open meanwhile - a connection waiting for a deferred reply isn't idle. The 1 s default is within raftjs's 2 s retry interval; over RICREST a resend of a request whose reply is still deferred is ignored.
- **Giving up:** if the work can't be started after all (e.g. a queue is full), call `getRestAPIEndpointManager()->getDeferredResponses().cancel(deferToken)` and reply before returning.
- **Main task only:** call `deferResponse()` and `completeDeferred()` on the main task (from the handler and from `loop()`). Work done in another task hands its result back to `loop()`, which completes the reply.
- **Late or orphaned replies:** `completeDeferred()` returns false if the request is no longer pending (e.g. it timed out). If the client has gone (e.g. an HTTP client disconnected), the reply is discarded.
- **A task for the work:** if the work is done in a task, give it a priority below the main task's (or pin it to the other core). At the same priority as the main task and not pinned, a CPU-bound task held the main task off for up to 300 ms at a time (ESP-IDF doesn't reliably time-slice equal-priority tasks when one is pinned and the other isn't). A task that reads or writes files needs its stack in internal RAM; one that doesn't can have it in PSRAM (`xTaskCreatePinnedToCoreWithCaps`, deleted with `vTaskDeleteWithCaps` from another task). For file system work use the shared file system worker rather than a task of your own.
- **Stats:** `sysmoddebug/RestAPI` returns the deferred-response counters: `pend` (pending now), `maxPend`, `def` (deferred), `cmpl` (completed), `tout` (timed out), `full` (refused, 16 pending), `noDef` (refused, transport can't defer), `unk` (completed after timing out, or unknown token) and `canc` (cancelled).

#### Example: work on the file system worker

The work runs on the worker task; `loop()` (on the main task) sees it is done and completes the reply. This is how [FileManager](RaftFileManagerSysMod) does its file reads, lists, deletes and hashes.

```cpp
struct FileJob
{
    uint32_t deferToken = 0;
    String respStr;
    std::atomic<bool> done{false};
};
std::list<std::shared_ptr<FileJob>> _fileJobs;

RaftRetCode MySysMod::apiCountLines(const String& reqStr, String& respStr, const APISourceInfo& sourceInfo)
{
    // The work (runs on the worker, or here) - it must not call code that expects the main task
    auto work = [reqStr]() {
        String resp;
        uint32_t numLines = countLinesInFile("/local/log.txt");      // slow file system work
        Raft::setJsonBoolResult(reqStr.c_str(), resp, true, ("\"lines\":" + String(numLines)).c_str());
        return resp;
    };
    RestAPIEndpointManager* pEndpointManager = getRestAPIEndpointManager();
    if (sourceInfo.canDefer && pEndpointManager &&
            (pEndpointManager->deferResponse(reqStr.c_str(), sourceInfo, 10000) == RAFT_RESP_DEFERRED))
    {
        auto pJob = std::make_shared<FileJob>();
        pJob->deferToken = sourceInfo.deferToken;
        if (!fileSystemWorker.submit([pJob, work]() { pJob->respStr = work(); pJob->done = true; }))
        {
            // The worker can't take it - do it here
            pJob->respStr = work();
            pJob->done = true;
        }
        _fileJobs.push_back(pJob);
        return RAFT_RESP_DEFERRED;
    }
    respStr = work();
    return RAFT_OK;
}

void MySysMod::loop()
{
    for (auto it = _fileJobs.begin(); it != _fileJobs.end(); )
    {
        if (!(*it)->done)
        {
            ++it;
            continue;
        }
        getRestAPIEndpointManager()->completeDeferred((*it)->deferToken, (*it)->respStr);
        it = _fileJobs.erase(it);
    }
}
```

`fileSystemWorker` (`FileSystemWorker.h`) runs jobs one at a time on its own task; `submit()` returns false if its queue is full.

#### Transports: accepting deferred responses

A transport that can deliver a response after the handler has returned calls `handleApiRequestDeferrable()` instead of `handleApiRequest()`. It sets `canDefer` and a `deferToken` in the source info, and if the endpoint defers, returns `RAFT_RESP_DEFERRED` and later calls the delivery function (on the main task) with the response:

```cpp
String retStr;
RaftRetCode retc = getRestAPIEndpointManager()->handleApiRequestDeferrable(reqStr.c_str(), retStr,
            APISourceInfo(myChannelID),
            [this](const String& deferredRespStr) { sendReply(deferredRespStr); });
if (retc != RAFT_RESP_DEFERRED)
    sendReply(retStr);
```

The serial console, command files and the remote logger work this way. [ProtocolExchange](ProtocolExchange#deferred-responses) and the web server use the deferred-response registry (`getDeferredResponses()`) directly, so they can match a response to its request by message number or connection.

---

## Complete Example

Here's a complete example SysMod with REST API endpoints:

```cpp
// MySysMod.h
#pragma once

#include "RaftSysMod.h"
#include "RestAPIEndpointManager.h"

class MySysMod : public RaftSysMod
{
public:
    MySysMod(const char* pModuleName, RaftJsonIF& sysConfig);
    virtual ~MySysMod();
    
    // Factory method for SysManager
    static RaftSysMod* create(const char* pModuleName, RaftJsonIF& sysConfig)
    {
        return new MySysMod(pModuleName, sysConfig);
    }

protected:
    virtual void setup() override;
    virtual void loop() override;
    virtual void addRestAPIEndpoints(RestAPIEndpointManager& endpointManager) override;

private:
    // API handlers
    RaftRetCode apiStatus(const String& reqStr, String& respStr, const APISourceInfo& sourceInfo);
    RaftRetCode apiConfig(const String& reqStr, String& respStr, const APISourceInfo& sourceInfo);
    RaftRetCode apiControl(const String& reqStr, String& respStr, const APISourceInfo& sourceInfo);
    
    // State
    int _counter = 0;
    bool _enabled = false;
    
    static constexpr const char* MODULE_PREFIX = "MySysMod";
};
```

```cpp
// MySysMod.cpp
#include "MySysMod.h"
#include "RaftUtils.h"

MySysMod::MySysMod(const char* pModuleName, RaftJsonIF& sysConfig)
    : RaftSysMod(pModuleName, sysConfig)
{
}

MySysMod::~MySysMod()
{
}

void MySysMod::setup()
{
    // Read config
    _enabled = configGetBool("enable", false);
    _counter = configGetLong("initialCount", 0);
    
    LOG_I(MODULE_PREFIX, "setup enabled=%d counter=%d", _enabled, _counter);
}

void MySysMod::loop()
{
    // Periodic processing
    if (_enabled)
    {
        _counter++;
    }
}

void MySysMod::addRestAPIEndpoints(RestAPIEndpointManager& endpointManager)
{
    // Status endpoint - GET /mymod or /mymod/status
    endpointManager.addEndpoint(
        "mymod",
        RestAPIEndpoint::ENDPOINT_CALLBACK,
        RestAPIEndpoint::ENDPOINT_GET,
        std::bind(&MySysMod::apiStatus, this, 
                  std::placeholders::_1, std::placeholders::_2, std::placeholders::_3),
        "Get status: mymod, mymod/status"
    );
    
    // Config endpoint - GET /myconfig?param=value
    endpointManager.addEndpoint(
        "myconfig",
        RestAPIEndpoint::ENDPOINT_CALLBACK,
        RestAPIEndpoint::ENDPOINT_GET,
        std::bind(&MySysMod::apiConfig, this,
                  std::placeholders::_1, std::placeholders::_2, std::placeholders::_3),
        "Configuration: myconfig?enable=1, myconfig?reset=1"
    );
    
    // Control endpoint - GET /mycontrol/start, /mycontrol/stop
    endpointManager.addEndpoint(
        "mycontrol",
        RestAPIEndpoint::ENDPOINT_CALLBACK,
        RestAPIEndpoint::ENDPOINT_GET,
        std::bind(&MySysMod::apiControl, this,
                  std::placeholders::_1, std::placeholders::_2, std::placeholders::_3),
        "Control: mycontrol/start, mycontrol/stop, mycontrol/reset"
    );
    
    LOG_I(MODULE_PREFIX, "addRestAPIEndpoints registered mymod, myconfig, mycontrol");
}

RaftRetCode MySysMod::apiStatus(const String& reqStr, String& respStr, 
                                 const APISourceInfo& sourceInfo)
{
    // Check for subcommand
    String subCmd = RestAPIEndpointManager::getNthArgStr(reqStr.c_str(), 1);
    
    // Build status response
    char extraJson[128];
    snprintf(extraJson, sizeof(extraJson),
        R"("enabled":%s,"counter":%d,"channelID":%u)",
        _enabled ? "true" : "false",
        _counter,
        sourceInfo.channelID
    );
    
    return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true, extraJson);
}

RaftRetCode MySysMod::apiConfig(const String& reqStr, String& respStr,
                                 const APISourceInfo& sourceInfo)
{
    // Parse parameters
    std::vector<String> params;
    std::vector<RaftJson::NameValuePair> nameValues;
    RestAPIEndpointManager::getParamsAndNameValues(reqStr.c_str(), params, nameValues);
    RaftJson queryJson = RaftJson::getJSONFromNVPairs(nameValues, true);
    
    // Process enable parameter
    if (queryJson.contains("enable"))
    {
        _enabled = queryJson.getBool("enable", _enabled);
        LOG_I(MODULE_PREFIX, "apiConfig enable=%d", _enabled);
    }
    
    // Process reset parameter
    if (queryJson.getBool("reset", false))
    {
        _counter = 0;
        LOG_I(MODULE_PREFIX, "apiConfig reset counter");
    }
    
    return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true);
}

RaftRetCode MySysMod::apiControl(const String& reqStr, String& respStr,
                                  const APISourceInfo& sourceInfo)
{
    // Get control command
    String command = RestAPIEndpointManager::getNthArgStr(reqStr.c_str(), 1);
    
    if (command.isEmpty())
    {
        return Raft::setJsonErrorResult(reqStr.c_str(), respStr, "noCommand");
    }
    
    if (command.equalsIgnoreCase("start"))
    {
        _enabled = true;
        LOG_I(MODULE_PREFIX, "apiControl start");
        return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true);
    }
    else if (command.equalsIgnoreCase("stop"))
    {
        _enabled = false;
        LOG_I(MODULE_PREFIX, "apiControl stop");
        return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true);
    }
    else if (command.equalsIgnoreCase("reset"))
    {
        _counter = 0;
        LOG_I(MODULE_PREFIX, "apiControl reset");
        return Raft::setJsonBoolResult(reqStr.c_str(), respStr, true);
    }
    
    return Raft::setJsonErrorResult(reqStr.c_str(), respStr, "unknownCommand");
}
```

### Testing the Endpoints

Once registered, the endpoints can be accessed via:

**HTTP (via RaftWebServer):**
```
GET http://192.168.1.100/api/mymod
GET http://192.168.1.100/api/myconfig?enable=1
GET http://192.168.1.100/api/mycontrol/start
```

**Serial Console:**
```
mymod
myconfig?enable=1
mycontrol/start
```

**BLE (via mobile app):**
The same command strings are sent via the BLE RICSerial protocol.

---

## API Reference

### RestAPIEndpointManager Methods

| Method | Description |
|--------|-------------|
| `addEndpoint(...)` | Register a new API endpoint |
| `getEndpoint(name)` | Get endpoint definition by name |
| `handleApiRequest(req, resp, sourceInfo)` | Handle an API request |
| `handleApiRequestDeferrable(req, resp, sourceInfo, deliveryFn)` | Handle an API request from a transport that can take a deferred response |
| `deferResponse(req, sourceInfo, timeoutMs, timeoutFn)` | Defer the response to a request (main task only) |
| `completeDeferred(deferToken, respStr)` | Send a deferred response (main task only); false if no longer pending |
| `getDeferredResponses()` | The deferred-response registry (`cancel()`, `isPending()`, stats) |
| `getNthArgStr(reqStr, n)` | Get nth path segment |
| `getParamsAndNameValues(reqStr, params, nvPairs)` | Parse path and query params |
| `getJSONFromRESTRequest(reqStr, elements)` | Get JSON representation of request |
| `getNumArgs(reqStr)` | Count path segments |
| `removeFirstArgStr(reqStr)` | Remove first path segment |
| `unencodeHTTPChars(str)` | Decode URL-encoded characters |

### Raft Response Helpers

| Method | Description |
|--------|-------------|
| `Raft::setJsonBoolResult(req, resp, rslt, otherJson)` | Create success/fail response |
| `Raft::setJsonErrorResult(req, resp, errorMsg, otherJson, retCode)` | Create error response |
| `Raft::setJsonResult(req, resp, rslt, errorMsg, otherJson)` | Create full response |

### RestAPIEndpoint Types

| Enum Value | Description |
|------------|-------------|
| `ENDPOINT_CALLBACK` | Standard callback endpoint |
| `ENDPOINT_NONE` | No endpoint (placeholder) |

### RestAPIEndpoint Methods

| Enum Value | Description |
|------------|-------------|
| `ENDPOINT_GET` | HTTP GET method |
| `ENDPOINT_POST` | HTTP POST method |
| `ENDPOINT_PUT` | HTTP PUT method |
| `ENDPOINT_DELETE` | HTTP DELETE method |
| `ENDPOINT_OPTIONS` | HTTP OPTIONS method |

### RaftRetCode Values

| Code | Value | Description |
|------|-------|-------------|
| `RAFT_OK` | 0 | Success |
| `RAFT_INVALID_DATA` | | Invalid parameters |
| `RAFT_NOT_IMPLEMENTED` | | Not implemented |
| `RAFT_OTHER_FAILURE` | | General failure |
| `RAFT_RESP_DEFERRED` | | Response deferred, sent later with `completeDeferred()` |

---

## Best Practices

1. **Always return JSON responses** - All channels expect JSON-formatted responses

2. **Use the helper functions** - `Raft::setJsonBoolResult()` and friends ensure consistent formatting

3. **Validate input parameters** - Check for required arguments before processing

4. **Handle missing arguments gracefully** - Return meaningful error messages

5. **Log important operations** - Use `LOG_I()` for debugging (can be disabled in production)

6. **Keep handlers efficient** - API handlers should complete quickly; do long operations from `loop()`, a task or the file system worker and [defer the response](#deferred-responses-long-running-requests)

7. **Document your endpoints** - Provide clear descriptions in the `addEndpoint()` calls

8. **Consider all channels** - Your endpoint may be called via HTTP, BLE, or Serial

9. **Use meaningful endpoint names** - Short, descriptive names that follow URL conventions

10. **Group related functionality** - Use path segments for sub-commands rather than many separate endpoints
