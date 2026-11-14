# Device Data Publishing

## Overview

The DeviceManager automatically publishes device data through the StatePublisher system and supports two dedicated topics: `devjson` and `devbin`. When DeviceManager is initialized, it registers these publication topics with the StatePublisher, providing both message generation and state change detection capabilities. When a client application subscribes to device data it can chose either of these topics:
- `devjson` is human readable and good for debugging, it is relatively inefficient though
- `devbin` is a binary format, more efficient and is better for production

Both formats support three device states:

| State | Value | Description |
|-------|-------|-------------|
| Online | 1 | Device is currently responding on the bus |
| Offline | 0 | Device was previously online but is no longer responding (may come back) |
| Pending Deletion | 2 | Device is offline and marked for removal — this is the **final message** for the device |

See [Device State Lifecycle](#device-state-lifecycle) for the full state transition diagram.

## Data Source Registration

DeviceManager registers as a data source during its `postSetup()` phase. For each publication topic, two callback functions are provided:

1. **Message Generator Callback**: Creates the actual message content (JSON or binary format)
2. **State Detector Callback**: Determines if device data has changed since the last publication

### Registration Code

```cpp
// Register JSON data source
getSysManager()->registerDataSource("Publish", "devjson", 
    [this](const char* messageName, CommsChannelMsg& msg, uint16_t topicIndex) {
        String statusStr = getDevicesDataJSON(topicIndex);
        msg.setFromBuffer((uint8_t*)statusStr.c_str(), statusStr.length());
        return true;
    },
    [this](const char* messageName, std::vector<uint8_t>& stateHash) {
        return getDevicesHash(stateHash);
    }
);

// Register binary data source
getSysManager()->registerDataSource("Publish", "devbin", 
    [this](const char* messageName, CommsChannelMsg& msg, uint16_t topicIndex) {
        std::vector<uint8_t> binaryData = getDevicesDataBinary(topicIndex);
        msg.setFromBuffer(binaryData.data(), binaryData.size());
        return true;
    },
    [this](const char* messageName, std::vector<uint8_t>& stateHash) {
        return getDevicesHash(stateHash);
    }
);
```

### Registration Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| Module Name | `const char*` | The SysMod name to register with (`"Publish"` for StatePublisher) |
| Topic Name | `const char*` | Publication topic identifier (`"devjson"` or `"devbin"`) |
| Message Generator | Lambda/Function | Callback that generates the message data when publication is triggered. Receives the `topicIndex` assigned by the StatePublisher so it can be embedded in the output. |
| State Detector | Lambda/Function | Callback that computes a hash to detect data changes |

## Message Generator Callbacks

The message generator callback is invoked by StatePublisher when it's time to publish data to subscribed clients. The callback must populate a `CommsChannelMsg` object with the current device data.

### DevJSON Message Generator

```cpp
[this](const char* messageName, CommsChannelMsg& msg, uint16_t topicIndex) {
    String statusStr = getDevicesDataJSON(topicIndex);
    msg.setFromBuffer((uint8_t*)statusStr.c_str(), statusStr.length());
    return true;
}
```

**Process:**
1. Calls `getDevicesDataJSON(topicIndex)` to generate a JSON string with the topic index and current device data
2. Converts the string to a byte buffer
3. Stores the buffer in the message object
4. Returns `true` to indicate success

The JSON format uses **bus numbers** (integers) as first-level keys, with device data nested underneath.

### DevBIN Message Generator

```cpp
[this](const char* messageName, CommsChannelMsg& msg, uint16_t topicIndex) {
    std::vector<uint8_t> binaryData = getDevicesDataBinary(topicIndex);
    msg.setFromBuffer(binaryData.data(), binaryData.size());
    return true;
}
```

**Process:**
1. Calls `getDevicesDataBinary(topicIndex)` to generate a compact binary representation including the topic index
2. Stores the binary data directly in the message object
3. Returns `true` to indicate success

The binary format provides the same information as JSON but in a more compact encoding suitable for bandwidth-constrained channels.

## State Detector Callback (Hashing Mechanism)

The state detector callback is used by StatePublisher to determine if device data has changed since the last publication. This enables efficient "publish on change" behavior without having to generate full messages for comparison.

### Hash Computation

Both `devjson` and `devbin` topics use the same state detector:

```cpp
[this](const char* messageName, std::vector<uint8_t>& stateHash) {
    return getDevicesHash(stateHash);
}
```

The `getDevicesHash()` method computes a hash based on **device data timestamps**:

```cpp
void DeviceManager::getDevicesHash(std::vector<uint8_t>& stateHash) const
{
    // Initialize hash to two bytes
    stateHash.assign(2, 0);

    // Check all buses for data changes
    for (RaftBus* pBus : raftBusSystem.getBusList())
    {
        if (pBus)
        {
            // Get timestamp of last device identification/poll
            uint32_t identPollLastMs = pBus->getDeviceInfoTimestampMs(true, true);
            
            // XOR timestamp bytes into hash
            stateHash[0] ^= (identPollLastMs & 0xff);
            stateHash[1] ^= ((identPollLastMs >> 8) & 0xff);
        }
    }

    // Check all devices for data changes
    RaftDevice* pDeviceListCopy[DEVICE_LIST_MAX_SIZE];
    uint32_t numDevices = getDeviceListFrozen(pDeviceListCopy, DEVICE_LIST_MAX_SIZE, true);

    for (uint32_t devIdx = 0; devIdx < numDevices; devIdx++)
    {
        RaftDevice* pDevice = pDeviceListCopy[devIdx];
        
        // Get timestamp of last device poll
        uint32_t identPollLastMs = pDevice->getDeviceInfoTimestampMs(true, true);
        
        // XOR timestamp bytes into hash
        stateHash[0] ^= (identPollLastMs & 0xff);
        stateHash[1] ^= ((identPollLastMs >> 8) & 0xff);
    }
}
```

### How the Hash Works

1. **Initialization**: A 2-byte hash vector is created and initialized to zeros

2. **Bus Data Timestamps**: For each bus in the system:
   - Retrieves the timestamp of the last device identification/poll operation
   - XORs the low 2 bytes of the timestamp into the hash

3. **Device Data Timestamps**: For each device in the system:
   - Retrieves the timestamp of the last device poll operation
   - XORs the low 2 bytes of the timestamp into the hash

4. **Result**: A 2-byte hash value that changes whenever any device data is updated

### Change Detection

StatePublisher compares the hash from successive calls:
- **Hash unchanged**: Device data hasn't changed, no need to publish (for `"change"` or `"timeorchange"` triggers)
- **Hash changed**: Device data has been updated, publish message to subscribed clients

This mechanism is efficient because:
- No need to generate full messages just to check for changes
- XOR operation is fast and combines multiple timestamps into a compact hash
- Timestamp-based detection automatically captures any device data updates

### Thread Safety

The code uses a "frozen copy" of the device list to ensure thread-safe access:
```cpp
RaftDevice* pDeviceListCopy[DEVICE_LIST_MAX_SIZE];
uint32_t numDevices = getDeviceListFrozen(pDeviceListCopy, DEVICE_LIST_MAX_SIZE, true);
```

This prevents issues if devices are added/removed while generating data or computing hashes. Note that once created devices are never destroyed and never moved in memory. While this behaviour may result in slightly higher memory consumption, if devices are connected and disconnected from the I2C bus for instance, it ensures efficient processing since no locking is required when iterating over devices.

## Integration with StatePublisher

Once registered, StatePublisher manages these data sources automatically:

1. **Subscription Required**: Clients must explicitly subscribe to `devjson` or `devbin` via the `/subscription` REST API
2. **Trigger Evaluation**: StatePublisher evaluates triggers based on subscription settings:
   - `"time"`: Publishes at the configured rate
   - `"change"`: Calls `getDevicesHash()` to detect changes, publishes only when hash differs
   - `"timeorchange"`: Combines both - publishes at the configured rate OR when data changes
3. **Message Generation**: When publishing is triggered, StatePublisher calls the appropriate message generator callback
4. **Delivery**: The generated message is sent to all clients subscribed to that topic on their respective channels

No manual intervention is required - the callbacks handle all data generation and change detection automatically.

## DevJSON Message Format

The `devjson` topic publishes device data in a hierarchical JSON structure organized by bus number and device address. No whitespace is present in the published format — the examples below are pretty-printed for clarity.

### Top-level Structure

```json
{
    "_t": <topicIndex>,
    "_v": 1,
    "<busNumber>": { ... },
    "<busNumber>": { ... }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `_t` | integer | Topic index. Same value as the `topicIndex` byte in the corresponding devbin frame. See [Topic Index Resolution](#topic-index-resolution) below. |
| `_v` | integer | Format version. `1` for v1. Absent in legacy (pre-versioned) messages. |
| `"0"` | object | Devices directly connected (not on a bus). Key is always `"0"`. |
| `"1"`, `"2"`, … | object | Devices on bus 1, bus 2, … Key is the bus number as a decimal string. |

### Example Message

For instance, this is the published data for two magnetic rotation sensor devices (MT6701 and AS5600, which only publish angle data):

```json
{
    "_t": 2,
    "_v": 1,
    "1": {
        "6": {
            "x": "fb2305e0",
            "t": 123400,
            "_o": 1,
            "_i": 16
        },
        "36": {
            "x": "fb5c0bbd",
            "t": 123401,
            "_o": 1,
            "_i": 15
        }
    }
}
```

### Key Hierarchy

| Level | Key Format | Description | Example |
|-------|-----------|-------------|---------|
| **Top-level** | `_t`, `_v`, or bus number (string) | Metadata fields or bus index as a decimal string | `"_t"`, `"_v"`, `"0"`, `"1"`, `"2"` |
| **Second-level** | Device address (string) | Device address as a lowercase hex string, no `0x` prefix, no leading zeros | `"6"`, `"36"`, `"6a"` |
| **Third-level** | Device attributes | Device data fields (see below) | `x`, `t`, `_o`, `_i` |

### Device Address Notation

Device addresses in devjson messages are represented as **lowercase hex strings without a `0x` prefix and without leading zeros** — the same format as `RaftDeviceID::toString()`:

| I2C address | devjson key |
|-------------|-------------|
| 0x06        | `"6"`       |
| 0x36        | `"36"`      |
| 0x48        | `"48"`      |
| 0x49        | `"49"`      |
| 0x6A        | `"6a"`      |

This same convention applies to REST API `addr` parameters and `deviceid` strings (e.g., `deviceid=1_6a`). The `address` field in the corresponding devbin record holds the same value as a 32-bit big-endian unsigned integer.

### Device Attribute Fields

Each device object contains the following fields:

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `x` | string | Hex-encoded device poll payload (same bytes as `pollData` in the devbin record) | `"fb2305e0"` |
| `t` | integer | Timestamp in milliseconds (device-local, wraps at approximately 49 days) | `123401` |
| `_o` | integer | Online state: `1` = online, `0` = offline, `2` = pending deletion (see [Device States](#device-state-lifecycle)) | `1` |
| `_i` | number | Device type index — use the DeviceTypeRecords API or `/devman/typeinfo` to resolve to a device type key and decode schema | `16` |
| `_s` | object | (Optional) Bus-level status information | See Bus Status below |

Additional fields may appear depending on device type (e.g. decoded sensor values added by the bus driver).

### Data Encoding in the `x` Field

The `x` field contains hex-encoded binary data made up of one or more **poll results**. Each poll result is:

1. **Timestamp** (2 bytes, big-endian): the time of the poll in units of 100 µs (`DevicePollingInfo::POLL_RESULT_RESOLUTION_US`), taken from the low 16 bits so it wraps every 6.5536 s
2. **Poll data** (`resp.b` bytes): the bytes read by the poll commands, decoded according to the device type schema

The data structure is:
```
[ts hi][ts lo][poll data: resp.b bytes]  [ts hi][ts lo][poll data: resp.b bytes]  ...
```

#### Timestamp Encoding

The timestamp is written by the bus driver as `setBEUInt16(timeUs / 100)` and read back by decoders (`DeviceTypeRuntimeDecoder`, raftjs `extractTimestampAndAdvanceIdx`) as `getBEUInt16 × 100` µs. Because it wraps every 6.5536 s, a decoder keeps per-device state and adds `65536 × 100` µs to its offset whenever a timestamp is lower than the previous one (raftjs treats a drop of more than 10 ms as a wrap). The `t` field (milliseconds) can be used to anchor the unwrapped time to device time.

#### Attribute Data Encoding

After the timestamp come the poll data bytes, decoded according to the device's poll response schema (`devInfoJson.resp`), which can be retrieved using the `/devman/typeinfo` API endpoint (see [DeviceManager REST API](DeviceManagerRESTAPI#1-devmantypeinfo)).

Each attribute is decoded according to its specification in the schema (see [Device Type Record Format](DeviceTypeRecordFormat)):
- The `t` field is a Python `struct`-style type code which gives the size, signedness and byte order (`<` little-endian, `>` big-endian; e.g. `>h`, `<H`, `B`)
- Masks, shifts, sign handling, divisor (`d`), addend (`a`) and lookup tables are then applied
- Devices with a custom decoder (`resp.c`) are decoded by that code instead, which may produce several samples from one poll result
- The poll data size is given by the `b` field in the poll response metadata (excluding the 2 timestamp bytes)

**Example:**
For a magnetic rotation sensor with a single 2-byte angle attribute (`resp.b` = 2):
- `x`: `"439b05e0"` decodes to:
  - Timestamp: `0x439b` = 17307 × 100 µs = 1730.7 ms (modulo the 6.5536 s wrap)
  - Attribute values: `0x05e0` decoded according to the angle attribute's schema

To decode the data:
1. Extract the 2-byte big-endian timestamp from the beginning
2. Use the device type schema (from `/devman/typeinfo`) to parse the following `resp.b` bytes
3. Each attribute's bytes are decoded according to its type (`t` field) and transform fields (`d`, `a`, etc.)

### Multiple Data Points

A single `x` field may contain multiple poll results when the device buffers more than one result between publishes (`pollInfo.s` / `numSamples`). The poll results are concatenated in **fixed-size slots of `resp.b + 2` bytes** (the size of the firmware's poll result ring buffer slots), so they are split by that stride:
- Each poll result has its own timestamp
- A variable-length poll (e.g. a FIFO read with `r{...}`) that read fewer bytes than `resp.b` is zero-filled to the full slot size; its actual length is not available in devjson (devbin carries it as the per-sample length, so devbin is preferred for such devices)

Separately, a single poll result can contain multiple **samples** when the device type has a custom decoder that emits them (e.g. a FIFO read decoded with `next;`). In that case the time between samples is given by the `us` field in the poll response metadata (default: 1000 microseconds) - see [Inter-Sample Time](DeviceTypeRecordFormat#inter-sample-time-us).

### Bus Status Information

The `_s` field (if present) contains bus-level status information:

```json
{
    "1": {
        "_s": {
            // Bus status fields
        }
    }
}
```

This is used to report the overall health and state of the bus itself, separate from individual devices.

### Complete Example with Multiple Buses

```json
{
    "_t": 2,
    "_v": 1,
    "0": {
        "6a": {
            "x": "a1b2c3d4e5f6",
            "t": 123400,
            "_o": 1,
            "_i": 12
        },
        "76": {
            "x": "1234567890ab",
            "t": 123400,
            "_o": 1,
            "_i": 8
        }
    },
    "1": {
        "38": {
            "x": "fedcba987654",
            "t": 123401,
            "_o": 1,
            "_i": 15
        },
        "6": {
            "x": "fb2305e0",
            "t": 123401,
            "_o": 0,
            "_i": 16
        }
    }
}
```

This example shows:
- **Bus 0**: Two devices (I2C addresses 0x6A → `"6a"` and 0x76 → `"76"`)
- **Bus 1**: Two devices (I2C addresses 0x38 → `"38"` and 0x06 → `"6"`)
- Device at bus 1, address `"6"` is offline (`_o: 0`)

### Topic Index Resolution

The `_t` integer identifies which publish source generated the message. To map an index to a human-readable topic name:

**At subscription time** — the `apiSubscription` response includes a `"topics"` array:
```json
{"rslt":"ok","topics":[{"name":"devjson","idx":2},{"name":"devbin","idx":3}]}
```

**At any time** — `GET /api/pubtopics` returns all registered sources:
```json
{"rslt":"ok","topics":[{"name":"MultiStatus","idx":0},{"name":"devjson","idx":2},{"name":"devbin","idx":3}]}
```

Topic indices are stable for the lifetime of a firmware session but should be re-fetched after reconnection or firmware update.

### Decoding Process

To decode a devjson message:

1. **Parse JSON**: Parse the JSON string to access the hierarchical structure

2. **Read Metadata**: Extract `_t` (topic index) and `_v` (format version) from the top level. Skip keys starting with `_` when iterating buses.

3. **Iterate Buses**: Loop through top-level string keys that are not prefixed with `_` (e.g. `"0"`, `"1"`, …). Each key is a decimal bus number.

4. **Check Bus Status**: Look for a `_s` field within the bus object to get bus-level status.

5. **Iterate Devices**: Loop through second-level keys (device addresses as lowercase hex strings, no `0x` prefix). Skip keys starting with `_`.

6. **Extract Device Metadata**:
   - Parse address from the hex string key (e.g. `"36"` → I2C address 0x36, `"6a"` → I2C address 0x6A)
   - Get device type index from `_i` field
   - Get online state from `_o` field (`0` = offline, `1` = online, `2` = pending deletion)
   - If `_o` is `2`, this is the final message for the device — remove it from tracking
   - Get timestamp from `t` field (milliseconds)

7. **Get Device Type Schema**: Call `/devman/typeinfo` API to get the poll response schema for the device type — this provides the attribute definitions needed to decode the `x` data

8. **Decode Data Field**:
   - Convert hex string in `x` field to byte array
   - Split it into poll results of `resp.b + 2` bytes
   - From each poll result, extract the 2-byte big-endian timestamp (100 µs units, wrapping) from the beginning
   - Parse attribute values from the remaining `resp.b` bytes according to the schema

9. **Apply Scaling**: Apply any divisors or units from the schema to get final values

### Device Type Index (`_i`)

The `_i` field contains an integer that identifies the device type. This index corresponds to the order in which device types are registered in the system. To get detailed information about a device type:

```
GET /devman/typeinfo?type=<typeName>
```

The response includes:
- Attribute names and types
- Units and ranges
- Data encoding format
- Poll response structure

See [DeviceManager REST API](DeviceManagerRESTAPI#1-devmantypeinfo) for details on the type information structure.

## DevBIN Message Format

The `devbin` topic publishes the same device data as `devjson` but in a compact binary format optimized for bandwidth-constrained channels (such as BLE).

### Frame Layout (Current Format)

A devbin frame starts with a 3-byte envelope followed by zero or more per-device records:

```
┌──────────────────────────────────────────────────────────────────┐
│ Byte 0     │ magic+version  │ 0xDB = devbin (valid range 0xDB–0xDF) │
│ Byte 1     │ topicIndex     │ 0x00–0xFE; 0xFF = no topic            │
│ Byte 2     │ envelopeSeqNum │ uint8, wrapping — detects dropped     │
│            │                │ frames on lossy channels              │
│ Bytes 3…N  │ device records (zero or more, back-to-back)           │
└──────────────────────────────────────────────────────────────────┘
```

A receiver should reject any frame whose first byte is not in the range `0xDB`–`0xDF`. The upper nibble `0xD` is a constant identifier; the lower nibble minus `0xA` gives the version number.

> **Transport prefix**: when a devbin frame is delivered as a published message (e.g. over BLE or WebSocket via the RICREST protocol), the transport layer prepends a 2-byte message type (e.g. `0x0080`). The envelope magic byte is therefore found at offset 2 of the received message. The offsets in this page are relative to the start of the devbin frame itself.

> **Older formats**: firmware built against RaftCore versions before v1.41.1 emits earlier devbin layouts (no envelope and/or different record framing). See [Format History and Backwards Compatibility](#format-history-and-backwards-compatibility) below.

### Per-Device Record Layout (Current Format)

Each record is self-framed with a 2-byte length prefix. Multiple records are concatenated with no separator. The minimum record body size is 8 bytes.

```
Offset  Size  Field
──────  ────  ──────────────────────────────────────────────────────
0       2     recordLen    uint16 big-endian
                           Number of bytes that follow (= record body size).
                           Minimum value is 8.
2       1     busInfo      Bit  [7]   : 1 = device online, 0 = offline
                           Bit  [6]   : 1 = pending deletion, 0 = normal
                           Bits [5:4] : reserved (should be 0)
                           Bits [3:0] : bus number (0–15)
                                        0 = directly connected (not on a bus)
                                        1… = bus index (matches devjson outer key)
3       4     address      uint32 big-endian
                           Bus address (e.g. I2C 7-bit address in bits [6:0]).
                           Combined with bus number, uniquely identifies the device.
7       2     devTypeIdx   uint16 big-endian
                           Index into the device-type table. Use the DeviceTypeRecords
                           API or /devman/typeinfo to resolve to a name and decode schema.
9       1     deviceSeqNum uint8, wrapping — per-device sequence counter for
                           detecting dropped records for an individual device.
10      *     samples      Length-prefixed samples, repeated to the end of the record:
                           [sampleLen (1 byte)][sampleData (sampleLen bytes)] × N
                           sampleData is the device poll payload (same bytes as the
                           hex-encoded `x` field in devjson: timestamp + attribute data).
```

> **Device identity**: the pair `(busNumber, address)` uniquely identifies a physical device within a devbin frame. This matches the devjson representation where bus number is the outer decimal-string key and address is the inner lowercase-hex-string key.

### busInfo Byte Encoding

The `busInfo` byte packs the following fields:

```
Bit 7    Bit 6    Bits 5-4   Bits 3-0
  |        |        |          |
  |        |        |          +--- Bus Number (0-15); 0 = directly connected
  |        |        +-------------- Reserved (should be 0)
  |        +----------------------- Pending Deletion Flag (1 = pending deletion)
  +-------------------------------- Online Flag (1 = online, 0 = offline)
```

**Examples:**
- `0x81` (binary `10000001`) = Bus 1, Online
- `0x01` (binary `00000001`) = Bus 1, Offline
- `0x82` (binary `10000010`) = Bus 2, Online
- `0x41` (binary `01000001`) = Bus 1, Pending Deletion

**Extraction:**
```cpp
busNumber        = busInfoByte & 0x0F;           // Bits 3:0
isOnline         = (busInfoByte & 0x80) != 0;    // Bit 7
isPendingDeletion = (busInfoByte & 0x40) != 0;   // Bit 6
```

**Interpreting device state from the flags:**

| `isOnline` | `isPendingDeletion` | State | Action |
|------------|---------------------|-------|--------|
| `true`     | `false`             | Online | Process poll data normally |
| `false`    | `false`             | Offline | Device unavailable, may return |
| `false`    | `true`              | Pending Deletion | Remove device from tracking — final message |

### Example Frame Breakdown (Current Format)

Using the example with two magnetic rotation sensors on bus 1 (I2C addresses 0x06 = 6 and 0x36 = 54), with topic index 3, each record carrying one 4-byte sample (2-byte timestamp + 2-byte angle):

```
Hex dump (whitespace added for clarity):
DB 03 07                       // envelope: magic 0xDB, topicIndex 3, envelopeSeqNum 7
00 0D                          // Record 1 recordLen: 13 bytes follow
81                             // busInfo: bus 1, online (0x81)
00 00 00 06                    // address: 6 (big-endian)
00 10                          // devTypeIdx: 16
2A                             // deviceSeqNum: 42
04                             // sampleLen: 4
43 9B 05 E0                    // sampleData: 0x439b05e0 (timestamp + angle)
00 0D                          // Record 2 recordLen: 13 bytes follow
81                             // busInfo: bus 1, online (0x81)
00 00 00 36                    // address: 54 (= 0x36) (big-endian)
00 0F                          // devTypeIdx: 15
07                             // deviceSeqNum: 7
04                             // sampleLen: 4
43 56 0B BD                    // sampleData: 0x43560bbd (timestamp + angle)
```

**Envelope:**
- Byte 0: `0xDB` — magic byte indicating devbin
- Byte 1: `3` — topic index (resolves to `"devbin"` via `GET /api/pubtopics`)
- Byte 2: `7` — envelope sequence number (increments by 1 per published frame, wraps at 255)

**Record 1 (device at address 6, I2C 0x06):**
- recordLen = `0x000D` (13 bytes)
- busInfo = `0x81` (bus 1, online)
- address = `0x00000006`
- devTypeIdx = `0x0010` (16)
- deviceSeqNum = `0x2A` (42)
- one sample: sampleLen = 4, sampleData = `0x439b05e0`

**Record 2 (device at address 54, I2C 0x36):**
- recordLen = `0x000D` (13 bytes)
- busInfo = `0x81` (bus 1, online)
- address = `0x00000036` (54 decimal)
- devTypeIdx = `0x000F` (15)
- deviceSeqNum = `0x07`
- one sample: sampleLen = 4, sampleData = `0x43560bbd`

A record containing several buffered samples simply repeats `[sampleLen][sampleData]` — e.g. two 7-byte accelerometer samples appear as `07 xx…(7 bytes) 07 xx…(7 bytes)` with `recordLen` covering the whole record body.

This carries the same information as the equivalent devjson message:
```json
{
    "_t": 2,
    "_v": 1,
    "1": {
        "6":  { "x": "439b05e0", "t": 123400, "_o": 1, "_i": 16 },
        "36": { "x": "43560bbd", "t": 123401, "_o": 1, "_i": 15 }
    }
}
```

### Poll Data Encoding

Each `sampleData` in a record holds one poll result in the **same format** as a poll result in the hex-encoded `x` field in devjson:

1. **Timestamp** (2 bytes, big-endian): time of the poll in 100 µs units, wrapping every 6.5536 s
2. **Attribute Values** (up to `resp.b` bytes): sensor readings encoded per device schema

The differences are that in devbin this data is already in binary form (in devjson it is hex-encoded as a string), and that each sample carries its own length, so a variable-length poll result is not padded.

**Example:**
- DevJSON: `"x": "439b05e0"` (hex string)
- DevBIN: `[0x43, 0x9b, 0x05, 0xe0]` (raw bytes)

Both represent the same data and are decoded identically using the device type schema.

### Versioning

| Magic byte  | Version | Notes                                          |
|-------------|---------|------------------------------------------------|
| `0xDB`      | 1       | Current. Per-device byte carries bus number.   |
| `0xDC`      | 2       | Reserved. Planned for connection-type field.   |
| `0xDD–0xDF` | 3–5     | Reserved for future use.                       |

> **Note**: the magic byte has remained `0xDB` across all envelope generations so far — it identifies the frame as devbin but does **not** distinguish the structural generations described in [Format History](#format-history-and-backwards-compatibility). Receivers that need to support older firmware must detect the generation structurally (see below).

### Decoding Process

To decode a current-format devbin frame:

1. **Validate Magic Byte**: Check that byte 0 is in the range `0xDB`–`0xDF`. Reject any frame outside this range. Extract version as `frame[0] - 0xDA`.

2. **Read Topic Index**: Byte 1 is the topic index (`0xFF` = no topic).

3. **Read Envelope Sequence Number**: Byte 2 — compare with the previous frame's value to detect dropped frames.

4. **Loop Through Records**: Starting at offset 3, for each record:

   a. **Read recordLen** (2 bytes, big-endian) — this is the size of the record body (bytes that follow, not including the 2 length bytes). Minimum valid value is 8.

   b. **Extract busInfo** (1 byte)
      - Bus number = `byte & 0x0F`
      - Online flag = `(byte & 0x80) != 0`
      - Pending deletion flag = `(byte & 0x40) != 0`
      - If pending deletion is set, this is the final message for this device — remove it from tracking

   c. **Extract address** (4 bytes, big-endian)

   d. **Extract devTypeIdx** (2 bytes, big-endian)

   e. **Extract deviceSeqNum** (1 byte) — per-device drop detection

   f. **Process samples** (remaining `recordLen − 8` bytes)
      - Read `sampleLen` (1 byte), then `sampleLen` bytes of sampleData
      - Each sampleData is decoded exactly like the devjson `x` field:
        extract timestamp, then parse attribute values using the device type schema
      - Repeat until the record body is exhausted

5. **Advance offset** by `recordLen + 2` bytes and repeat until the end of the frame.

### Decoding Pseudocode

```python
def decode_devbin(frame: bytes) -> dict:
    assert frame[0] in range(0xDB, 0xE0), "not a devbin frame"
    version   = frame[0] - 0xDA          # 1 for v1
    topic_idx = frame[1]                 # 0xFF = no topic
    env_seq   = frame[2]                 # wrapping frame counter
    records   = []
    offset    = 3
    while offset < len(frame):
        record_len = (frame[offset] << 8) | frame[offset + 1]
        body       = frame[offset + 2 : offset + 2 + record_len]
        bus_info   = body[0]
        is_online  = bool(bus_info & 0x80)
        is_pending_deletion = bool(bus_info & 0x40)
        bus_number = bus_info & 0x0F
        address    = int.from_bytes(body[1:5], 'big')
        dev_type   = int.from_bytes(body[5:7], 'big')
        dev_seq    = body[7]
        samples    = []
        pos        = 8
        while pos < len(body):
            sample_len = body[pos]
            samples.append(body[pos + 1 : pos + 1 + sample_len])
            pos += 1 + sample_len
        records.append({
            "bus": bus_number, "addr": address,
            "devType": dev_type, "online": is_online,
            "pendingDeletion": is_pending_deletion,
            "deviceSeq": dev_seq, "samples": samples,
        })
        offset += 2 + record_len
    return {"version": version, "topicIdx": topic_idx,
            "envelopeSeq": env_seq, "devices": records}
```

### Format History and Backwards Compatibility

The devbin format has evolved through three generations. The generation is determined by the RaftCore version the firmware was built against:

| Generation | RaftCore versions | Envelope | Record header | Samples |
|------------|-------------------|----------|---------------|---------|
| **Legacy** | ≤ v1.39.1 (e.g. RoboticalCogFW v1.9.5, which pins RaftCore v1.20.2) | none — records start at frame offset 0 | 7 bytes: busInfo, address, devTypeIdx | fixed-size, back-to-back: `[timestamp:2][payload:fixedSize] × N` — no per-sample length |
| **Transitional** | v1.39.2 – v1.40.1 | 2 bytes: magic (`0xDB`) + topicIndex | 7 bytes (as legacy) | fixed-size (as legacy) |
| **Current** | ≥ v1.41.1 | 3 bytes: magic (`0xDB`) + topicIndex + envelopeSeqNum | 8 bytes: adds deviceSeqNum | length-prefixed: `[sampleLen:1][sampleData] × N` |

Key differences introduced by the current format:

1. **3-byte envelope** — adds `envelopeSeqNum` for whole-frame drop detection.
2. **`deviceSeqNum`** byte after `devTypeIdx` — per-device drop detection.
3. **Length-prefixed samples** — each sample carries its own 1-byte length, allowing variable-length samples; legacy samples were fixed-size, derived from the device type schema.
4. **Pending-deletion flag** (`busInfo` bit 6) is only meaningful in the current format; legacy firmware never set it.

#### Legacy Example (same devices as above)

The same two rotation-sensor readings in the legacy format (RaftCore ≤ v1.39.1 / Cog v1.9.5):

```
Hex dump (whitespace added for clarity):
00 0B                          // Record 1 recordLen: 11 bytes follow (no envelope!)
81                             // busInfo: bus 1, online (0x81)
00 00 00 06                    // address: 6 (big-endian)
00 10                          // devTypeIdx: 16
43 9B 05 E0                    // sample: timestamp 0x439B + payload 0x05E0 (fixed size, no length prefix)
00 0B                          // Record 2 recordLen: 11 bytes follow
81                             // busInfo: bus 1, online (0x81)
00 00 00 36                    // address: 54 (big-endian)
00 0F                          // devTypeIdx: 15
43 56 0B BD                    // sample: timestamp 0x4356 + payload 0x0BBD
```

Side-by-side for record 1:

| Field | Legacy bytes | Current bytes |
|-------|-------------|----------------|
| envelope | — | `DB 03 07` (magic, topicIndex, envelopeSeqNum) |
| recordLen | `00 0B` (11) | `00 0D` (13) |
| busInfo | `81` | `81` |
| address | `00 00 00 06` | `00 00 00 06` |
| devTypeIdx | `00 10` | `00 10` |
| deviceSeqNum | — | `2A` |
| sample framing | — (fixed size from schema) | `04` (sampleLen) |
| sampleData | `43 9B 05 E0` | `43 9B 05 E0` |

Other behavioural differences of legacy firmware relevant to decoders:

- **Direct-connected devices** all report bus `0`, address `0`, so multiple direct devices collide on the same bus/address pair; decoders must disambiguate using `devTypeIdx`. Current firmware assigns distinct addresses.
- **`devman/typeinfo` URL form**: legacy firmware only supports `devman/typeinfo?bus=<busNum>&type=<devTypeIdx>`; current firmware also supports `devman/typeinfo?deviceid=<bus>_<addrHex>`.
- Some legacy device type records declare a payload size (`resp.b`) that does not match the actual fixed sample stride; decoders should prefer a stride derived from the attribute schema (`resp.a` struct sizes) when the declared size does not divide the record's sample area evenly.

#### Detecting the Format Generation

A decoder that must support all generations can detect them structurally:

1. Peek the first byte of the frame (after any transport prefix). If `(byte & 0xF0) == 0xD0` an envelope is present; otherwise assume the legacy format (no envelope). This is unambiguous in practice because the first byte of a legacy frame is the high byte of `recordLen`, which is far below `0xD0` for realistic record sizes.
2. If an envelope is present, probe for a valid record at offset 3 (current, 3-byte envelope) and fall back to offset 2 (transitional, 2-byte envelope). A "valid record" has a plausible `recordLen` relative to the bytes remaining in the frame.
3. Resolve the record body layout **per record**, not per frame: using the device type schema, check whether interpreting the body as `[sampleLen][sampleData]…` yields sample lengths that exactly tile the record; otherwise treat it as fixed-size legacy samples. This handles combinations such as an envelope with legacy record bodies (transitional firmware).

The reference implementation of this detection is `DeviceManager.handleClientMsgBinary` in the [raftjs](https://github.com/robdobsn/raftjs) library (see `devdocs/devbin-protocol-versioning.md` in that repo).

### Comparison: DevJSON vs DevBIN

| Aspect | DevJSON | DevBIN |
|--------|---------|--------|
| **Size** | Larger (text + hex encoding) | Smaller (binary) |
| **Readability** | Human-readable | Requires decoding |
| **Parsing** | JSON parser + hex conversion | Direct binary parsing |
| **Best For** | WiFi, WebSockets, debugging | BLE, serial, bandwidth-constrained |
| **Frame header** | `_t` (integer) + `_v` (integer) top-level fields | 3-byte envelope: magic/version + topic index + envelope seq num |
| **Bus Number** | Decimal string key | Bits [3:0] of `busInfo` byte |
| **Device Address** | Lowercase hex string, no `0x` prefix | 32-bit big-endian integer |
| **Online Status** | `_o` field (0 = offline, 1 = online, 2 = pending deletion) | Bit [7] (online) + Bit [6] (pending deletion) of `busInfo` byte |
| **Device Type** | `_i` field | 16-bit big-endian `devTypeIdx` |
| **Payload** | `x` field (hex string) + `t` field (ms timestamp) | Length-prefixed `[sampleLen][sampleData]` samples (sampleData includes timestamp) |

### Size Comparison Example

For the same two devices:

**DevJSON**: ~130 bytes (JSON structure + hex strings)
```json
{"_t":2,"_v":1,"1":{"6":{"x":"439b05e0","t":123400,"_o":1,"_i":16},"36":{"x":"43560bbd","t":123401,"_o":1,"_i":15}}}
```

**DevBIN**: 33 bytes (raw binary)
```
DB 03 07
00 0D 81 00 00 00 06 00 10 2A 04 43 9B 05 E0
00 0D 81 00 00 00 36 00 0F 07 04 43 56 0B BD
```

The binary format is approximately **4× smaller** for this example, with even greater savings for larger messages.

## Device State Lifecycle

Devices published via `devjson` and `devbin` follow this state lifecycle:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ┌─────────┐     responds      ┌────────┐                      │
│  │ INITIAL │ ─────────────────►│ ONLINE │◄─────────────┐       │
│  └─────────┘                   └────────┘              │       │
│       │                            │                   │       │
│       │ no response                │ no response       │       │
│       │                            │ (timeout)         │       │
│       ▼                            ▼                   │       │
│  ┌─────────────┐              ┌─────────┐              │       │
│  │ (discarded) │              │ OFFLINE │──────────────┘       │
│  └─────────────┘              └─────────┘   responds           │
│                                    │                           │
│                                    │ cleanup timer             │
│                                    ▼                           │
│                          ┌──────────────────┐                  │
│                          │ PENDING_DELETION │                  │
│                          └──────────────────┘                  │
│                                    │                           │
│                                    │ published to clients      │
│                                    │ then removed              │
│                                    ▼                           │
│                             ┌──────────┐                       │
│                             │ (deleted)│                       │
│                             └──────────┘                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### State Descriptions

| State | `_o` / flags | Description |
|-------|-------------|-------------|
| **Online** | `_o=1` / `isOnline=true` | Device is responding normally. Poll data in the `x` / `pollData` field should be processed. |
| **Offline** | `_o=0` / `isOnline=false, isPendingDeletion=false` | Device stopped responding but may come back. Keep the device in the UI but mark it as unavailable. |
| **Pending Deletion** | `_o=2` / `isPendingDeletion=true` | Device is offline and will be removed from firmware tracking. This is the **final message** for this device — clients should remove it from their UI and tracking data. |

### Important Notes

1. **Final Message**: When `_o=2` (JSON) or `isPendingDeletion=true` (binary), this is the **final message** for that device. The device will be removed from firmware tracking and no further messages will be sent.

2. **Cleanup Timing**: The firmware sends the pending deletion message before removing the device, giving clients time to update their UI and clean up resources.

3. **Re-connection**: If a device with the same address comes back online after deletion, it will be treated as a new device and will go through the identification process again.

4. **Bus 0**: Direct-connected devices (not on a bus) use bus number `0`.

## Related Documentation

- [Registering as a Data Source](RegisteringAsADataSource) - General information about data source registration
- [StatePublisher SysMod](RaftStatePublisherSysMod) - Publication and subscription system
- [DeviceManager SysMod](DeviceManager) - DeviceManager features and API

## Showing devices in a client

Published data carries the device ID and the device type index only. A client gets the rest from `devman/typeinfo?deviceid=<id>`, or for every device at once from `devman/listdevs`:

- **`displayName`**: what to show for the device. It is the device name if one is set, otherwise the type display name plus the device ID (e.g. `Accelerometer & Gyroscope 1_68`), so two devices of the same type can be told apart. Use it rather than forming a name yourself.
- **`name`**: the device name, if one is set.
- **`deviceTypeKey`**: the device type key, e.g. `MPU6050`. `devinfo.type` usually repeats it but differs for two Robotical records, so don't identify a type by `devinfo.type`.
- **`devinfo.name`**: the type display name.

In [raftjs](https://github.com/robdobsn/raftjs) from 2.6, these are `DeviceState.displayName`, `deviceName`, `deviceTypeKey` and `busNum`, and `DeviceTypeInfo.typeDisplayName`. Three older fields stay with their current meaning but are deprecated: `DeviceTypeInfo.name` (overwritten by the device name), `DeviceState.deviceType` and `DeviceState.busName` (which holds the bus number). See `devdocs/device-identity-fields.md` in that repo.
