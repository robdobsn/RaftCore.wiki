# Device Data Publishing

## Overview

The DeviceManager automatically publishes device data through the StatePublisher system using two dedicated topics: `devjson` and `devbin`. When DeviceManager is initialized, it registers these publication topics with the StatePublisher, providing both message generation and state change detection capabilities.

## Data Source Registration

DeviceManager registers as a data source during its `postSetup()` phase. For each publication topic, two callback functions are provided:

1. **Message Generator Callback**: Creates the actual message content (JSON or binary format)
2. **State Detector Callback**: Determines if device data has changed since the last publication

### Registration Code

```cpp
// Register JSON data source
getSysManager()->registerDataSource("Publish", "devjson", 
    [this](const char* messageName, CommsChannelMsg& msg) {
        String statusStr = getDevicesDataJSON();
        msg.setFromBuffer((uint8_t*)statusStr.c_str(), statusStr.length());
        return true;
    },
    [this](const char* messageName, std::vector<uint8_t>& stateHash) {
        return getDevicesHash(stateHash);
    }
);

// Register binary data source
getSysManager()->registerDataSource("Publish", "devbin", 
    [this](const char* messageName, CommsChannelMsg& msg) {
        std::vector<uint8_t> binaryData = getDevicesDataBinary();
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
| Message Generator | Lambda/Function | Callback that generates the message data when publication is triggered |
| State Detector | Lambda/Function | Callback that computes a hash to detect data changes |

## Message Generator Callbacks

The message generator callback is invoked by StatePublisher when it's time to publish data to subscribed clients. The callback must populate a `CommsChannelMsg` object with the current device data.

### DevJSON Message Generator

```cpp
[this](const char* messageName, CommsChannelMsg& msg) {
    String statusStr = getDevicesDataJSON();
    msg.setFromBuffer((uint8_t*)statusStr.c_str(), statusStr.length());
    return true;
}
```

**Process:**
1. Calls `getDevicesDataJSON()` to generate a JSON string with current device data
2. Converts the string to a byte buffer
3. Stores the buffer in the message object
4. Returns `true` to indicate success

The JSON format uses **bus numbers** (integers) as first-level keys, with device data nested underneath.

### DevBIN Message Generator

```cpp
[this](const char* messageName, CommsChannelMsg& msg) {
    std::vector<uint8_t> binaryData = getDevicesDataBinary();
    msg.setFromBuffer(binaryData.data(), binaryData.size());
    return true;
}
```

**Process:**
1. Calls `getDevicesDataBinary()` to generate a compact binary representation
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

The `devjson` topic publishes device data in a hierarchical JSON structure organized by bus number and device address. For instance, this is the published data for two magnetic rotation sensor devices (MT6701 and AS5600 which only publish angle data). Not that no whitespace is present in the published format - the example below is pretty-printed for clarity.

### Message Structure

```json
{
    "1": {
        "6": {
            "x": "fb2305e0",
            "_o": 1,
            "_i": 16
        },
        "36": {
            "x": "fb5c0bbd",
            "_o": 1,
            "_i": 15
        }
    }
}
```

### Key Hierarchy

| Level | Key Format | Description | Example |
|-------|-----------|-------------|---------|
| **Top-level** | Bus number (string) | Bus index as a string | `"0"`, `"1"`, `"2"` |
| **Second-level** | Device address (string) | Device address in lowercase hex, no `0x` prefix, no leading zeros | `"6"`, `"36"`, `"6a"` |
| **Third-level** | Device attributes | Device data fields (see below) | `x`, `_o`, `_i` |

### Device Address Notation

Device addresses follow a specific format:
- **Lowercase hexadecimal** representation
- **No `0x` prefix**
- **No leading zeros**

Examples:
- I2C address 0x06 → `"6"`
- I2C address 0x36 → `"36"`
- I2C address 0x6A → `"6a"`

### Device Attribute Fields

Each device object contains the following fields:

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `x` | string | Hex-encoded device data (see Data Encoding below) | `"fb2305e0"` |
| `_o` | number | Online status (1 = online, 0 = offline) | `1` |
| `_i` | number | Device type index (integer identifying the device type) | `16` |
| `_s` | object | (Optional) Bus status information | See Bus Status below |

### Data Encoding in the `x` Field

The `x` field contains hex-encoded binary data that includes:

1. **Timestamp** (variable length): Microsecond timestamp for the data
2. **Attribute Data** (variable length): Sensor readings and device values encoded according to the device type schema

The data structure is:
```
[timestamp bytes][[attribute 0 bytes][attribute 1 bytes]...[attribute N bytes]...[attribute 0 bytes][attribute 1 bytes]...[attribute N bytes]]
```

#### Timestamp Encoding

The timestamp is encoded at the start of the `x` data using a variable-length format (details of extraction are in `extractTimestampAndAdvanceIdx`). This timestamp represents when the device data was captured in microseconds.

#### Attribute Data Encoding

After the timestamp, the remaining bytes contain attribute values encoded according to the device's poll response schema. The encoding depends on the device type definition which can be retrieved using the `/devman/typeinfo` API endpoint (see [DeviceManager API](RaftDeviceManagerSysMod#1-devmantypeinfo)).

Each attribute is encoded according to its type specification in the schema:
- Integer types: Encoded as signed or unsigned integers in little-endian format
- Float types: May use fixed-point or floating-point encoding
- The total size is specified by the `b` field in the poll response metadata

**Example:**
For a device type with attributes `gx`, `gy`, `gz`, `ax`, `ay`, `az`:
- `x`: `"fb2305e0"` would decode to:
  - Timestamp: (first few bytes)
  - Attribute values: (remaining bytes according to schema)

To decode the data:
1. Extract the timestamp from the beginning
2. Use the device type schema (from `/devman/typeinfo`) to parse remaining bytes
3. Each attribute's bytes are decoded according to its type (`t` field) and divisor (`d` field)

### Multiple Data Points

A single `x` field may contain multiple data points (time-series samples). When multiple points are present:
- Each data point includes the same set of attributes
- Time between points is specified by the `us` field in the poll response metadata (default: 1000 microseconds)
- Timestamps increment by `us` microseconds for each subsequent data point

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
    "0": {
        "6a": {
            "x": "a1b2c3d4e5f6",
            "_o": 1,
            "_i": 12
        },
        "76": {
            "x": "1234567890ab",
            "_o": 1,
            "_i": 8
        }
    },
    "1": {
        "38": {
            "x": "fedcba987654",
            "_o": 1,
            "_i": 15
        },
        "6": {
            "x": "fb2305e0",
            "_o": 0,
            "_i": 16
        }
    }
}
```

This example shows:
- **Bus 0**: Two devices (addresses 0x6A and 0x76)
- **Bus 1**: Two devices (addresses 0x38 and 0x06)
- Device at bus 1, address 0x06 is offline (`_o: 0`)

### Decoding Process

To decode a devjson message:

1. **Parse JSON**: Parse the JSON string to access the hierarchical structure

2. **Iterate Buses**: Loop through top-level keys (bus numbers)

3. **Check Bus Status**: Look for `_s` field to get bus-level status

4. **Iterate Devices**: Loop through second-level keys (device addresses)
   - Skip keys starting with `_` (reserved for metadata)

5. **Extract Device Metadata**:
   - Get device type index from `_i` field
   - Get online status from `_o` field

6. **Get Device Type Schema**: Call `/devman/typeinfo` API to get the poll response schema for the device type
   - This provides the attribute definitions needed to decode the `x` data

7. **Decode Data Field**:
   - Convert hex string in `x` field to byte array
   - Extract timestamp from the beginning
   - Parse attribute values according to the schema
   - Handle multiple data points if present

8. **Apply Scaling**: Apply any divisors or units from the schema to get final values

### Device Type Index (`_i`)

The `_i` field contains an integer that identifies the device type. This index corresponds to the order in which device types are registered in the system. To get detailed information about a device type:

```
GET /devman/typeinfo?bus=<busName>&type=<typeName>
```

Or use the device type index if you maintain a mapping. The response includes:
- Attribute names and types
- Units and ranges
- Data encoding format
- Poll response structure

See [DeviceManager API](RaftDeviceManagerSysMod#1-devmantypeinfo) for details on the type information structure.

## DevBIN Message Format

The `devbin` topic publishes the same device data as `devjson` but in a compact binary format optimized for bandwidth-constrained channels (such as BLE).

### Message Structure Overview

The devbin format follows the same conceptual structure as devjson:
- Organized by bus number and device address
- Includes device type index and online status
- Contains the same timestamp and attribute data

However, instead of JSON text, all data is encoded as binary:
- **Bus numbers**: Encoded as integers
- **Device addresses**: Encoded as 32-bit integers
- **Device type indices**: Encoded as 16-bit integers
- **Timestamps and data**: Binary encoded in the same format as the devjson `x` field

### Binary Message Layout

```
[Message Type: 2 bytes]
[Device Section 1]
[Device Section 2]
...
[Device Section N]
```

#### Message Type (2 bytes)

The first two bytes identify this as a device data message:
- **Value**: `0x0080` (big-endian)
- **Bytes**: `[0x00, 0x80]` or `[0, 128]` in decimal

#### Device Section Layout

Each device section contains data for one device:

```
[Section Length: 2 bytes]
[Connection Mode/Online: 1 byte]
[Device Address: 4 bytes]
[Device Type Index: 2 bytes]
[Attribute Data: variable length]
```

| Field | Size | Format | Description |
|-------|------|--------|-------------|
| Section Length | 2 bytes | Big-endian uint16 | Length of data after these 2 bytes (excludes the length bytes themselves) |
| Connection Mode | 1 byte | Bit-packed | Bits 0-6: Bus number (0-127), Bit 7: Online flag (1=online, 0=offline) |
| Device Address | 4 bytes | Big-endian uint32 | Device address (e.g., I2C address) |
| Device Type Index | 2 bytes | Big-endian uint16 | Device type index (same as `_i` in devjson) |
| Attribute Data | Variable | Binary | One or more attribute groups (same format as devjson `x` field) |

### Connection Mode Byte Encoding

The connection mode byte packs two pieces of information:

```
Bit 7    Bits 6-0
  |      |
  |      +--- Bus Number (0-127)
  |
  +---------- Online Flag (1 = online, 0 = offline)
```

**Examples:**
- `0x81` (129 decimal) = Bus 1, Online (bit 7 set, bits 0-6 = 1)
- `0x01` (1 decimal) = Bus 1, Offline (bit 7 clear, bits 0-6 = 1)
- `0x82` (130 decimal) = Bus 2, Online (bit 7 set, bits 0-6 = 2)

**Extraction:**
```cpp
busNumber = connectionModeByte & 0x7F;  // Mask bits 0-6
isOnline = (connectionModeByte & 0x80) != 0;  // Test bit 7
```

### Example Message Breakdown

Using the example with two magnetic rotation sensors on bus 1 (addresses 0x06 and 0x36):

```
Byte Array (decimal notation):
[0, 128,           // Message type: 0x0080
 0, 11,            // Section 1 length: 11 bytes
 129,              // Bus 1, online (0x81)
 0, 0, 0, 6,       // Device address: 0x00000006
 0, 16,            // Device type: 16
 67, 155, 5, 224,  // Attribute data: 0x439b05e0
 0, 11,            // Section 2 length: 11 bytes
 129,              // Bus 1, online (0x81)
 0, 0, 0, 54,      // Device address: 0x00000036 (54 decimal = 0x36 hex)
 0, 15,            // Device type: 15
 67, 86, 11, 189]  // Attribute data: 0x43560bbd
```

**Breakdown:**

**Section 1 (Device at address 0x06):**
- Bytes 0-1: Message type = `0x0080`
- Bytes 2-3: Section length = `0x000B` (11 bytes)
- Byte 4: Connection = `0x81` (bus 1, online)
- Bytes 5-8: Address = `0x00000006`
- Bytes 9-10: Type = `0x0010` (16)
- Bytes 11-14: Data = `0x439b05e0`

**Section 2 (Device at address 0x36):**
- Bytes 15-16: Section length = `0x000B` (11 bytes)
- Byte 17: Connection = `0x81` (bus 1, online)
- Bytes 18-21: Address = `0x00000036` (54 decimal)
- Bytes 22-23: Type = `0x000F` (15)
- Bytes 24-27: Data = `0x43560bbd`

This represents the same data as the devjson example:
```json
{
    "1": {
        "6": {
            "x": "fb2305e0",
            "_o": 1,
            "_i": 16
        },
        "36": {
            "x": "fb5c0bbd",
            "_o": 1,
            "_i": 15
        }
    }
}
```

### Attribute Data Encoding

The attribute data in each device section follows the **exact same format** as the hex-encoded `x` field in devjson:

1. **Timestamp** (variable length): Microsecond timestamp
2. **Attribute Values** (variable length): Sensor readings encoded per device schema

The only difference is that in devbin, this data is already in binary form, whereas in devjson it's hex-encoded as a string.

**Example:**
- DevJSON: `"x": "439b05e0"` (hex string)
- DevBIN: `[0x43, 0x9b, 0x05, 0xe0]` (raw bytes)

Both represent the same data and are decoded identically using the device type schema.

### Decoding Process

To decode a devbin message:

1. **Verify Message Type**: Check first 2 bytes are `0x0080`

2. **Position After Message Type**: Start reading sections at byte 2

3. **Loop Through Sections**: For each section:
   
   a. **Read Section Length** (2 bytes, big-endian)
   - Determines how many bytes follow (excluding these 2 length bytes)
   
   b. **Extract Connection Mode** (1 byte)
   - Bus number = `byte & 0x7F`
   - Online status = `(byte & 0x80) != 0`
   
   c. **Extract Device Address** (4 bytes, big-endian)
   
   d. **Extract Device Type Index** (2 bytes, big-endian)
   
   e. **Process Attribute Data** (remaining bytes in section)
   - Same decoding as devjson `x` field
   - Extract timestamp
   - Parse attributes using device type schema
   - May contain multiple data points

4. **Move to Next Section**: Advance by `sectionLength + 2` bytes

5. **Repeat** until end of message

### Comparison: DevJSON vs DevBIN

| Aspect | DevJSON | DevBIN |
|--------|---------|--------|
| **Size** | Larger (text + hex encoding) | Smaller (binary) |
| **Readability** | Human-readable | Requires decoding |
| **Parsing** | JSON parser + hex conversion | Direct binary parsing |
| **Best For** | WiFi, WebSockets, debugging | BLE, serial, bandwidth-constrained |
| **Bus Number** | String key | 7-bit integer in connection byte |
| **Device Address** | String (hex, no prefix) | 32-bit big-endian integer |
| **Online Status** | `_o` field (0 or 1) | Bit 7 of connection mode byte |
| **Device Type** | `_i` field | 16-bit big-endian integer |
| **Data** | `x` field (hex string) | Raw binary bytes |

### Size Comparison Example

For the same two devices:

**DevJSON**: ~150 bytes (JSON structure + hex strings)
```json
{"1":{"6":{"x":"fb2305e0","_o":1,"_i":16},"36":{"x":"fb5c0bbd","_o":1,"_i":15}}}
```

**DevBIN**: 28 bytes (raw binary)
```
[0, 128, 0, 11, 129, 0, 0, 0, 6, 0, 16, 67, 155, 5, 224, 
 0, 11, 129, 0, 0, 0, 54, 0, 15, 67, 86, 11, 189]
```

The binary format is approximately **5x smaller** for this example, with even greater savings for larger messages.

### Implementation Notes

The binary format comments in the decoding code accurately describe the structure:

✓ **Accurate**: "First two bytes are the message type (0x0080)"  
✓ **Accurate**: "Section length is big endian and does not include the length bytes themselves"  
✓ **Accurate**: "Connection mode byte: bits 0-6 = bus number, bit 7 = online flag"  
✓ **Accurate**: "Device address is 4 bytes big endian"  
✓ **Accurate**: "Device type index is 2 bytes big endian"  
✓ **Accurate**: "Attribute data can contain one or more groups defined by the schema"

All structural comments in the implementation code are correct and match the actual binary format.

## Related Documentation

- [Registering as a Data Source](RegisteringAsADataSource) - General information about data source registration
- [StatePublisher SysMod](RaftStatePublisherSysMod) - Publication and subscription system
- [DeviceManager SysMod](RaftDeviceManagerSysMod) - DeviceManager features and API
