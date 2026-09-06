# I2C Device Identification and Polling

## Overview

After I2C device scanning detects that a device is present at an address (device responds to I2C transactions), the system performs three sequential operations:

1. **Device Type Identification**: Determine what specific type of device is present
2. **Device Initialization**: Configure the device for operation  
3. **Device Polling**: Regularly retrieve data from the device

This page covers these three distinct phases of device lifecycle management.

## Device Type Records

The system maintains a database of known device types in `DeviceTypeRecords`. For a comprehensive reference on the full record format — including `devInfoJson`, binary response decoding and actions — see [Device Type Record Format](DeviceTypeRecordFormat).

Each device type record contains:

| Field | Description | Example |
|-------|-------------|---------|
| `deviceType` | Name of the device type | `"LSM6DS"`, `"MT6701"` |
| `addresses` | I2C addresses where this device may be found | `"0x6a,0x6b"` |
| `detectionValues` | Commands to identify the device type | `"0x75=0x6a"` (WHO_AM_I check) |
| `initValues` | Commands to initialize the device | `"0x10=0x60"` (configure register) |
| `pollInfo` | Configuration for polling the device | See Polling section |
| `pollDataSizeBytes` | Size of data returned by each poll | `12` |
| `devInfoJson` | Device information, polled data response format and actions — see [Device Type Record Format](DeviceTypeRecordFormat#devinfojson) | Manufacturer, description, response decode schema, actions |
| `pollResultDecodeFn` | Function to decode poll results | C++ function pointer |

### Base and Extended Records

**Base Device Type Records:**
- Stored in flash memory (const data)
- Generated from device definition files
- Covers common I2C devices (IMUs, sensors, displays, etc.)
- Organized into scan priority lists for efficient detection

**Extended Device Type Records:**
- Created dynamically at runtime
- Stored in RAM (with PSRAM support if available)
- Added by custom device classes or application code
- Maximum of 64 extended records
- Allow applications to add support for new device types

### Adding Extended Device Types

Custom devices can register their own device type records:

```cpp
DeviceTypeRecordDynamic devTypeRec(
    "CUSTOM_SENSOR",                    // Device type name
    "0x48,0x49",                        // I2C addresses
    "0x00=0x1234",                      // Detection (WHO_AM_I)
    "0x01=0x80",                        // Initialization
    "c=01=r6&i=100&s=10",               // Polling info
    6,                                  // Poll data size
    "{\"name\":\"Custom\",\"desc\":\"Custom Sensor\"}", // Device info JSON
    myDecodeFunction                    // Decode function
);

uint16_t deviceTypeIndex = 0;
deviceTypeRecords.addExtendedDeviceTypeRecord(devTypeRec, deviceTypeIndex);
```

Extended device type addresses are automatically added to the highest scan priority list for fast detection.

## Device Type Detection

When scanning detects a device online, the `DeviceIdentMgr` attempts to identify its type.

### Detection Process

1. **Get Candidate Types**: Query `DeviceTypeRecords` for all device types registered at the detected address
2. **Iterate Candidates**: Try each candidate type's detection sequence
3. **Execute Detection Commands**: Send write/read sequences and check responses
4. **Match Results**: Compare read data against expected values using masks
5. **Record Type**: Store the identified device type index if a match is found

### Detection Record Format

Detection records specify how to identify a device:

```
detectionValues: "writeHex=readCheck"
```

**Write Data:**
- Hex string: `"0x75"` or `"75"` - register address to read
- Can be multiple bytes: `"0x0F30"` - write to register 0x0F, subregister 0x30

**Read Check:**
Multiple formats supported:

| Format | Example | Description |
|--------|---------|-------------|
| Hex value | `"0x6a"` | Expect exact value 0x6a |
| Multiple options | `"0x6a,0x6c"` | Accept 0x6a OR 0x6c |
| Binary mask | `"0b11xx00xx"` | Check specific bits (x = don't care) |
| Read N bytes | `"r4"` | Read 4 bytes (any value accepted) |

### Detection Example: LSM6DS IMU

```
detectionValues: "0x75=0x6a,0x6c"
```

This means:
1. Write `0x75` (WHO_AM_I register address)
2. Read 1 byte
3. Check if result is `0x6a` (LSM6DSL) OR `0x6c` (LSM6DSM)
4. If match → device identified as LSM6DS type

### Binary Mask Detection

For devices without unique WHO_AM_I registers, binary masks allow checking specific bits:

```
detectionValues: "0x00=0b11110001"
```

- `1` = must be 1
- `0` = must be 0  
- `x` = don't care (bit ignored)

Example: `"0b111xx001"` matches `0b11100001`, `0b11101001`, `0b11110001`, `0b11111001`

### Multiple Detection Sequences

Complex devices may require multiple read operations for identification:

```
detectionValues: "0x75=0x6a&0xD0=0x60,0x61"
```

This requires:
- Register 0x75 must return 0x6a, AND
- Register 0xD0 must return 0x60 OR 0x61

### Detection Timing

**Pause After Send:**
Some devices need time after write before read:

```
detectionValues: "0x75=r1p50"
```

- `r1` = read 1 byte
- `p50` = pause 50ms after send before reading

This is used for devices that need time to prepare data.

### Detection Threshold

To avoid false positives from transient errors:
- Multiple consecutive successful detections required
- Typical threshold: 3-5 successful detection sequences
- Prevents misidentification due to bus noise or timing issues

## Device Initialization

After successful identification, devices are initialized using the `initValues` from their device type record.

### Initialization Process

1. **Parse Init Values**: Extract write/read pairs from `initValues` string
2. **Execute Init Commands**: Send each command in sequence
3. **Wait for Completion**: Allow bar access time between commands if specified
4. **Mark Initialized**: Device is ready for polling

### Init Values Format

```
initValues: "writeHex=readSpec&writeHex=readSpec&..."
```

Separated by `&` characters.

**Write Hex:**
- Hex string of bytes to write
- Example: `"0x1060"` writes bytes 0x10, 0x60

**Read Spec:**
- `r0` or empty: No read (write-only)
- `rN`: Read N bytes after write
- `p<ms>`: Bar access for N milliseconds after write

### Initialization Examples

**Write-Only Init (Common):**
```
initValues: "0x10=0x60&0x11=0x04"
```
- Write 0x60 to register 0x10
- Write 0x04 to register 0x11

**Init with Read Verification:**
```
initValues: "0x10=0x60=r1&0x11=0x04=r1"
```
- Write then read back to verify

**Init with Delays:**
```
initValues: "0x10=0x80=p100"
```
- Write 0x80 to register 0x10
- Wait 100ms (soft reset delay)

**Complex Initialization:**
```
initValues: "0x10=0x80=p100&0x11=0x60&0x12=0x04&0x13=0x10"
```
- Soft reset with 100ms delay
- Configure three registers

### Bar Access Time

Bar access (`pNN`) prevents the bus from being accessed for N milliseconds:

- **Purpose**: Allow device internal processing (soft reset, calibration, etc.)
- **Implementation**: Request marked with bar access time, scheduler respects it
- **Use Case**: After power-on, soft reset, or mode changes

### Init Failure Handling

If initialization fails:
- Device marked as not fully initialized
- Polling may be delayed or disabled
- Re-initialization attempted on next online transition
- Logged for debugging

## Extension Hooks

Two hooks on `RaftBusDevicesIF` let application code take part in bus activity without
driving the bus from another task. Both are optional and default to no-ops.

### Custom device identification

```cpp
enum class RaftDeviceIdentVerdict { NotMine, Handled, Deferred };

typedef RaftDeviceIdentVerdict (*RaftNewDeviceIdentFn)(
        BusElemAddrType address, DeviceStatus& deviceStatus, void* pCtx);

virtual void registerNewDeviceIdentHandler(RaftNewDeviceIdentFn fn, void* pCtx);
```

Called when a new device is detected, **before** the default address-based identification.
Use it for devices whose address does not indicate their type — the handler probes the device
instead.

| Verdict | Meaning |
|---------|---------|
| `NotMine` | Not this handler's device. Default address-based identification proceeds unchanged |
| `Handled` | Identified. The handler sets `deviceStatus.deviceTypeIndex`; the bus fills in the rest and the existing polling/decode pipeline is reused. Default identification is skipped |
| `Deferred` | Not yet identifiable (e.g. mid-arbitration). Leave the device unidentified and unpolled; retry on a later scan |

The handler runs in the scanner's context with the device's slot already selected, so it must
**not** acquire a bus lease.

> **Registration order is load-bearing.** Scanning is already running by the time `setup()`
> executes, so anything the handler depends on must exist before the handler is registered.
> Registering first and constructing dependencies afterwards leaves a window in which the
> handler runs with them null — and a handler that returns `Handled` in that window leaves the
> device permanently identified against the wrong state.

### Running work on the bus task

```cpp
typedef bool (*RaftBusTaskServiceFn)(void* pCtx);

virtual void registerBusTaskServiceHandler(RaftBusTaskServiceFn fn, void* pCtx);
```

Called once per bus-worker iteration, so application work that must drive the bus runs on the
task that owns it. The alternative — driving the bus from another task — is unsafe: the bus has
no lock, only a pause flag with no notion of an owner, so two such callers corrupt each other.

The handler **must return promptly** (a few ms). It shares the loop with polling, so long work
must be a state machine that yields, exactly as scanning is.

**Returning `true` means "I am mid-operation":** the worker then skips **device polling** for
that iteration, so a timed sequence of transactions does not queue behind polling traffic. Use
it only for work whose timing matters, and make sure it becomes false again — existing devices
are not polled while it is true.

> **Scanning is deliberately not suspended by this, and must not be.** Multiplexer recovery is
> driven by the scanner: `BusMultiplexers::taskService()` is empty, and it is `elemStateChange()`
> from a scan that re-detects and re-initialises a mux wedged by a device reset. A handler that
> resets devices depends on that recovery running.

### Stuck-bus helpers

```cpp
virtual bool isBusStuck() const;    // default false
virtual bool clearBusStuck();       // clock the bus until a device releases
```

A stuck bus is not the same as a busy or faulty device. Every address appears to ACK — an ACK
*is* the line pulled low — and every read returns zeros, so transaction results alone cannot
tell a wedged bus from a device answering with garbage. A caller that sees "everything ACKs,
every read is bad" should ask `isBusStuck()` rather than infer.

## Device Polling

Polling retrieves data from identified, initialized devices at regular intervals.

### Polling vs Scanning

| Operation | Scanning | Polling |
|-----------|----------|---------|
| **Purpose** | Detect device presence | Retrieve sensor data |
| **Target** | All addresses | Known online devices only |
| **Frequency** | Periodic background | Regular, device-specific |
| **Data Size** | Minimal (ACK/NACK) | Full sensor readings |
| **Processing** | Lightweight | May include decoding |

### Polling Configuration

Poll information is specified in the device type record's `pollInfo` field:

```
pollInfo: "c=writeHex=readSpec&writeHex=readSpec&...&i=intervalUs&s=numSamples&h=busHz"
```

**Parameters:**

| Parameter | Format | Description | Example |
|-----------|--------|-------------|---------|
| `c` | Command specs | Write/read sequences | `01=r6` |
| `i` | Interval | Poll interval in microseconds | `i=100000` (100ms) |
| `s` | Samples | Number of results to store | `s=10` |
| `h` or `busHz` | Bus frequency | I2C bus speed in Hz for this device's polls (0 or absent = use default) | `"h":400000` (400 kHz) |
| `hSlots` or `busHzSlots` | Slot filter | JSON array of slot numbers (0–63) to which `h` applies (absent or empty = all slots). **Requires JSON format pollInfo.** | `"hSlots":[4,5,6]` |

### Poll Command Format

Each poll command specifies a write/read operation:

```
writeHex=readSpec
```

**Write Hex:**
- Hex string: `"01"` - write 0x01 to device
- Multiple bytes: `"0F30"` - write 0x0F then 0x30

**Read Spec:**
- `rN`: Read N bytes
- Example: `r6` = read 6 bytes

### Polling Examples

**Simple Polling:**
```json
{
    "pollInfo": "c=01=r6&i=100000&s=10"
}
```
- Command: Write 0x01, read 6 bytes
- Interval: 100ms
- Store: 10 samples

**Multiple Poll Commands:**
```json
{
    "pollInfo": "c=22=r6&23=r6&i=50000&s=20"
}
```
- Command 1: Write 0x22, read 6 bytes (gyro data)
- Command 2: Write 0x23, read 6 bytes (accel data)
- Interval: 50ms
- Store: 20 samples (10 gyro + 10 accel pairs)

**High-Speed Polling:**
```json
{
    "pollInfo": "c=00=r2&i=1000&s=100"
}
```
- Command: Write 0x00, read 2 bytes
- Interval: 1ms (1000μs)
- Store: 100 samples (for burst data collection)

**Polling with Custom Bus Speed (compact string format):**
```json
{
    "pollInfo": "c=22=r6&23=r6&i=4800&s=20&h=400000"
}
```
- Command 1: Write 0x22, read 6 bytes
- Command 2: Write 0x23, read 6 bytes
- Interval: 4.8ms (~208 Hz)
- Store: 20 samples
- Bus speed: 400 kHz for this device's polls (restored to default after each poll)
- Note: `h` can also be specified as `busHz` in JSON format

**Polling with Bus Speed on Specific Slots:**

Slot filtering requires the JSON object format of pollInfo (e.g. in DeviceTypeRecords.json):
```json
{
    "pollInfo": { "c": "22=r6&23=r6", "i": 4800, "s": 20, "h": 400000, "hSlots": [4, 5, 6] }
}
```
Or using verbose key names:
```json
{
    "pollInfo": { "c": "22=r6&23=r6", "i": 4800, "s": 20, "busHz": 400000, "busHzSlots": [4, 5, 6] }
}
```
- Same polling commands as above
- Bus speed override only applies when the device is on slot 4, 5, or 6
- Devices on other slots are polled at the default bus speed
- This is useful when different slots have different electrical characteristics (e.g. cable length, capacitance)
- Slot numbers range from 0 to 63; the value is stored internally as a 64-bit bitmask

### Poll Result Storage

Poll results are stored with timestamps for efficient transmission:

**Storage Format:**
```
[Timestamp][Data 1][Data 2]...[Data N]
```

**Timestamp:**
- 2 bytes, wrap-around at 65536
- Resolution: 1ms (configurable)
- Allows reconstruction of exact timing

**Data:**
- Raw bytes from device
- Multiple samples stored contiguously
- Timestamp only stored once per poll

**Example Storage (6-byte sensor, 3 samples):**
```
[TS:2bytes][Sample1:6bytes][Sample2:6bytes][Sample3:6bytes] = 20 bytes total
```

### Polling Intervals

Poll intervals are device-specific and optimized for:

**Fast Polling (1-50ms):**
- IMU sensors (accelerometer, gyroscope)
- High-speed position encoders
- Time-critical control applications

**Medium Polling (50-500ms):**
- Temperature sensors
- Pressure sensors
- Environmental sensors

**Slow Polling (500ms-5s):**
- Configuration registers
- Status checks
- Battery monitors

### Setting polling configuration from API

The REST API endpoint `devman/devconfig` can be used to configure polling parameters for a device at runtime:
- `intervalUs` - sets the polling interval in microseconds
- `numSamples` - sets the number of buffered poll samples (changing this clears buffered data)
- `busHz` - sets the I2C bus speed in Hz for this device's polls (0 = revert to default)
- `busHzSlots` - comma-separated list of slot numbers to which `busHz` applies (omit = keep current mask; empty or `0` = all slots)

**Example:** Set 400 kHz bus speed for a device, but only on slots 4, 5, 6:
```
GET /devman/devconfig?deviceid=1_6a&busHz=400000&busHzSlots=4,5,6
```

See [DeviceManager REST API](DeviceManagerRESTAPI#5-devmandevconfig) for details.

### Partial Polling

For devices with multiple poll commands, polling can be interrupted and resumed:

- **Partial State**: Tracks which command is next
- **Resume**: Continues from last command on next cycle
- **Benefit**: Allows other devices to be polled without waiting for completion

**Use Case:**
Device with 4 poll commands taking 20ms total:
- Poll command 1 (5ms)
- Interrupted for other device
- Resume: Poll command 2 (5ms)
- Poll command 3 (5ms)
- Poll command 4 (5ms)

### Poll Data Decoding

Raw poll data is decoded for publishing:

**Device Type Decode Function:**
```cpp
typedef uint32_t (*DeviceTypeRecordDecodeFn)(
    const uint8_t* pPollBuf,           // Raw poll data
    uint32_t pollBufLen,               // Data length
    void* pStructOut,                  // Output structure
    uint32_t structOutSize,            // Output size
    uint16_t maxRecCount,              // Max records to decode
    RaftBusDeviceDecodeState& decodeState  // Decode state
);
```

**Decode State:**
- Handles timestamp wrap-around
- Tracks last timestamp for delta calculation
- Maintains device-specific decode context

**Decoding Process:**
1. Extract timestamp from poll result
2. Parse attribute data according to device schema
3. Apply scaling factors (divisors)
4. Convert to physical units
5. Store in structured format

### Poll Result Publishing

Decoded data is published via the StatePublisher system:

- **devjson Topic**: Human-readable JSON format
- **devbin Topic**: Compact binary format

See [Device Data Publishing](DeviceDataPublishing) for details on published formats.

### Polling Integration with Scanning

The scanner and poller coordinate to avoid conflicts:

- **Scanner Check**: Before scanning an address, check if it's being polled
- **Skip if Polling**: If address is being polled, scanner skips it
- **No Interference**: Polling operations (getting real data) are never interrupted by scanning

This ensures:
- No missed polls due to scanning
- No corrupt scan results due to polling
- Efficient bus utilization

## I2C Device Lifecycle

The complete lifecycle of a device from detection to data delivery:

```
Bus Scanning
    ↓
Device Responds (Address detected online)
    ↓
Device Type Identification
    ├─ Get candidate types for address
    ├─ Try detection sequences
    ├─ Match against expected values
    └─ Record device type index
    ↓
Device Initialization
    ├─ Parse init values
    ├─ Execute init commands
    ├─ Wait for bar access times
    └─ Mark as initialized
    ↓
Device Polling Begins
    ├─ Parse poll configuration
    ├─ Schedule polls at specified interval
    ├─ Execute poll commands
    ├─ Store results with timestamps
    └─ Decode and publish data
    ↓
Ongoing Polling
    ├─ Regular data collection
    ├─ Publish on change or time
    ├─ Monitor device health
    └─ Handle offline transitions
```

### State Transitions

| State | Description | Next States |
|-------|-------------|-------------|
| **Offline** | Device not detected | Online (if responds to scan) |
| **Online Unidentified** | Responds but type unknown | Identified (if detection succeeds) |
| **Identified** | Type known | Initialized (after init commands) |
| **Initialized** | Ready for use | Polling (start data collection) |
| **Polling** | Actively collecting data | Offline (if stops responding) |

### Dynamic Bus Speed

The bus speed can be changed on a per-device basis for polling. When a device has a `busHz` value set (either in its device type record or via the REST API), the system will:

1. Save the current bus frequency before the poll
2. Switch the I2C bus to the specified frequency
3. Execute the poll commands
4. Restore the original bus frequency

This is useful when a device can operate at a higher (or lower) speed than other devices on the same bus. The speed change is done per-poll, so other devices continue to be polled at the default speed.

**Slot Filtering:** The `busHzSlots` parameter allows restricting the speed override to specific multiplexer slots. This is useful when:
- Different slots have different cable lengths or capacitance
- Some slots have level shifters with bandwidth limitations
- Only certain physical locations support higher speeds

When `busHzSlots` is not set (or is empty), the speed override applies to all slots.

### Polling Rate Optimization

Consider these factors when setting poll intervals:

**Bus Bandwidth:**
- Multiple devices share the I2C bus
- Fast polling of many devices can saturate bus
- Calculate total bandwidth: `Sum(DeviceSize / PollInterval)`

**Device Response Time:**
- Some devices need time to prepare data
- Check device datasheet for conversion times
- Add margin for bus overhead

**Application Requirements:**
- Control loops need faster updates
- Monitoring can use slower updates
- Balance precision with efficiency

**Example Calculation:**
- 3 devices, 6 bytes each
- Bus speed: 400 kHz
- Per-device poll time: ~0.5ms
- Minimum interval: 2ms (to avoid 100% bus utilization)
- Recommended: 10ms (20% bus utilization)

## Performance Considerations

### Detection Performance

- **Priority Lists**: Common devices detected faster
- **Threshold Detection**: 3-5 attempts avoids false positives
- **Parallel Scanning**: Multiple addresses per scan cycle
- **Smart Skip**: Don't re-detect stable devices

### Polling Performance

- **Burst Reading**: Read multiple registers in one transaction
- **Result Buffering**: Store multiple samples before publishing
- **Timestamp Compression**: 2-byte timestamps reduce overhead
- **Binary Format**: Publish binary for bandwidth-constrained channels

### Memory Management

- **Device Records**: Const data in flash (base types)
- **Poll Buffers**: Sized per device type
- **Result Storage**: Ring buffers for efficiency
- **PSRAM Support**: Large datasets moved to external RAM

## Debugging

### Detection Issues

Enable debug flags:
```cpp
#define DEBUG_DEVICE_INFO_RECORDS
#define DEBUG_LOOKUP_DEVICE_TYPE_BY_INDEX
#define DEBUG_LOOKUP_DEVICE_TYPE_BY_NAME
```

Common issues:
- Device not at expected address
- Wrong WHO_AM_I value (check datasheet)
- Timing issues (add pause after send)
- Multiple candidates (refine detection)

### Initialization Issues

Enable debug flags:
```cpp
#define DEBUG_DEVICE_INIT_REQS
```

Common issues:
- Wrong register addresses
- Insufficient bar access time
- Bit endianness (MSB vs LSB)
- Device requires specific init sequence

### Polling Issues

Enable debug flags:
```cpp
#define DEBUG_POLL_REQUEST_REQS
#define DEBUG_DEVICE_INFO_PERFORMANCE
```

Common issues:
- Poll interval too fast (bus saturation)
- Wrong read size
- Decode function issues
- Timestamp wrap-around handling

## API Access

### Get Device Type Info

```
GET /devman/typeinfo?type=<typeName>
```

Returns complete device type information including poll schema.

**Example:**
```
GET /devman/typeinfo?type=LSM6DS
```

**Response:**
```json
{
    "req": "/devman/typeinfo?type=LSM6DS",
    "devinfo": {
        "name": "LSM6DS",
        "desc": "6-Axis IMU",
        "manu": "ST",
        "type": "LSM6DS",
        "resp": {
            "b": 12,
            "a": [
                {"n": "gx", "t": "<h", "u": "dps", ...},
                {"n": "gy", "t": "<h", "u": "dps", ...},
                ...
            ]
        }
    },
    "dtIdx": 16,
    "rslt": "ok"
}
```

## Related Documentation

- [I2C Bus](I2CBus) - I2C bus configuration and bus worker task overview
- [I2C Device Scanning](I2CDeviceScanning) - How devices are detected on the bus
- [Device Data Publishing](DeviceDataPublishing) - How device data is published
- [DeviceManager SysMod](DeviceManager) - DeviceManager features and API
- [DeviceManager Settings](DeviceManagerSettings) - Configuration settings
