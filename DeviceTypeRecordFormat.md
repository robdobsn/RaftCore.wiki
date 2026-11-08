# Device Type Record Format

## Overview

A **Device Type Record** defines everything Raft needs to discover, identify, initialise, poll, decode and control a specific I2C (or BLE) device. Records are stored one per file (RaftCore's in `devtypes/records/<Key>.json`; a project chooses the records it compiles in with [`DeviceTypeSources.json`](DeviceTypeSources)) and are compiled into C++ constant data at build time by `ProcessDevTypeJsonToC.py`. A catalogue file (`{"devTypes": {"<Key>": {...}}}`, such as a SysType's `DevTypes.json` or a runtime [device type file](DeviceManagerSettings#device-type-file)) holds records in the same form.

Each record serves three purposes:

1. **Plug-and-play discovery** — addresses, detection sequences, initialisation commands and polling configuration (documented in [I2C Device Identification and Polling](I2CDeviceIdentificationAndPolling)).
2. **Binary data decoding** — the `devInfoJson` object describes the binary poll-response format so that decoder code can be generated (C++, MicroPython, or JavaScript) and data can be decoded on the fly.
3. **Device actions** — the `actions` array inside `devInfoJson` describes writable commands (servo angle, LED brightness, sample-rate configuration, etc.) so that clients can discover and send them without hard-coded knowledge of each device.

---

## Top-Level Record Structure

Each key inside the top-level `"devTypes"` object is a **device type key**, the unique identifier of the record (called the *device type name* in earlier documentation). Its value is a record with the following fields:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `deviceType` | string | no | The device type key again. Optional: the build fills it in from the key, and fails if it is present and differs |
| `addresses` | string | yes | I2C address(es) where this device can appear. Formats: single `"0x6a"`, list `"0x1d,0x53"`, range `"0x10-0x18"` |
| `detectionValues` | string | yes | Detection (identification) sequence — see [Detection Values](#detection-values) |
| `initValues` | string | yes | Initialisation write sequence — see [Init Values](#init-values) |
| `initCode` | object | no | Code computing values written by `initValues`, or deciding whether a step is done, from bytes it read (e.g. a calibration-dependent setting) — see [Computed init values](#computed-init-values-initcode) |
| `pollInfo` | object | yes | Polling configuration — see [Poll Info](#poll-info) |
| `scanPriority` | string or number | no | `"high"`, `"medium"` or `"low"` (or `1`, `2`, `3`). `"high"` puts the **first** address in the fast-scan list and any other addresses in the medium list. Omit for normal (lowest) priority |
| `probeOnly` (or `excludeFromAddrMap`) | bool | no | `true` keeps the record out of the address → type map, the reserved addresses and the scan-priority lists, so it is never matched by address. Such a record can only be selected by a [custom identification handler](I2CDeviceIdentificationAndPolling#custom-device-identification) (used for Robotical RSAO devices) |
| `identPriority` | number | no | -128 to 127, default 0. Records at the same address are tried in descending `identPriority`, then descending detection strength (the number of bits `detectionValues` compares - none for a record without detection), then in catalogue order; the first whose detection matches wins |
| `scanWhilePolled` | boolean | no | Default `true`. `false`: while the device is online and polled, the bus scanner doesn't probe its address, however slowly it's polled; its presence comes from its polls (it goes offline after 3 failed polls). For a device that a scan probe disturbs: the SCD30 stops producing data when probed every few seconds. Normally a device polled less often than once a second is also probed, so its removal is seen quickly |
| `generalCall` | string | no | Bytes the bus sends to the I2C general call address (0x00) while scanning, for a device that stays off the bus until it gets one - e.g. `"0x04"` for the Excelitas CaliPile, which answers only the general call after power-up and loads its address from EEPROM on 0x04. Hex, 1 to 4 bytes; it can't start with `0x00` or `0x06` (the general call reset, which would reset every device that supports it). Only enabled records' general calls are sent, each once. In the fast and slow scan modes the bus sends them on one slot at a time in turn (a slot also passes the main bus; with no multiplexer, on the main bus), a round of every slot taking the I2C bus setting `generalCallRoundMs` (default 2000), so a device plugged in later is woken within about that time. Every device on that slot and the main bus receives it - most ignore a general call - so a record with one must have a `_warning` saying so. (RaftCore versions after 1.64.0, RaftI2C versions after 1.24.0) |
| `wakeNack` | boolean | no | `true` for a device that NACKs the I2C transfer that wakes it from sleep and then answers the next one - e.g. the CY8CMBR3106S CapSense controller, asleep within about 0.6 s of its last transfer. The I2C bus tries a NACKed access at the record's addresses once more after the bus setting [`wakeNackRetryUs`](I2CBus) (default 1000 µs), for scanning, identification, init, polls and `cmdraw` alike. Without it, such a device is found only if something else has just woken it, and slow polls fail. Only enabled records' addresses are retried (RaftCore versions after 1.67.0, RaftI2C versions after 1.25.0) |
| `probeByRead` | boolean | no | `true` for a device that mishandles an address-only (zero-length) I2C transfer, which is the scanner's usual presence probe. For example, after one the MCP9600/MCP9601 stops answering until its power is cycled, so without this field it is lost within seconds of power-up. The bus sends any address-only access at the record's addresses as a 1-byte read instead, and discards the byte; the device ACKs a read the same way. This covers every scanner probe (background, confirm and offline checks), on every path. Only enabled records' addresses are affected. The rule applies to whatever chip is at those addresses, so a record should claim only addresses where a read probe is safe for the other parts that may be there: the MCP960x record claims 0x63, 0x66 and 0x67, and leaves out the chip's other addresses, which VCNL4040, SCD30, SCD40 and STCC4 use. This includes the Raft I2C central's resynchronisation after a failed access (see [NACKed Writes and Bus Resynchronisation](I2CBus#nacked-writes-and-bus-resynchronisation)), which then probes the reserved address 0x7F. (RaftCore versions after 1.67.0, RaftI2C versions after 1.25.0) |
| `hwTypeId` | string | no | Hardware type ID: the ID the device reports when an identification hook probes it, as `"<scheme>:<value>"` - the scheme names the hook's numbering (see [Hardware type ID schemes](#hardware-type-id-schemes)), e.g. `"rsao:0x0084"`. Matched exactly, so the value must be written in the scheme's canonical form. Looked up with `deviceTypeRecords.getRecordByHwTypeId()`. Each ID should belong to one record: the build warns about an ID used by more than one record (lookups find the first), and a device type file record with an ID another record already uses is rejected. `deviceTypeId`, its old name (a number with no scheme), is an error from RaftCore 1.60.0 |
| `hwProbeEffects` | object | no | What identification hooks' probes do to the device, keyed by scheme, e.g. `{"rsao":{"effect":"none","basis":"bench"}}` - see [Hardware probe effects](#hardware-probe-effects). Checked, but not compiled into the firmware; read by tooling |
| `disable` | bool or string | no | `true`: the record starts disabled (not used for identification); `"claim"`: disabled, but its addresses stay claimed (reserved, and identification hooks aren't run there). A later catalogue file can disable an earlier file's record with an entry that has only this field, e.g. `"VCNL4040": {"disable": true}` |
| `_notes` | string | no | Human-readable notes (ignored by the build system) |
| `_warning` | string | no | What selecting the record entails beyond the device itself, for the person choosing records - e.g. that it makes the bus send a general call. A wildcard selection leaves the record out unless its key is in the selection's `acknowledge`, and the build, `raft devtypes` and the Device Types app report it - see [Records with a warning](DeviceTypeSources#records-with-a-warning-_warning-acknowledge). Not compiled in, and left out of type files. A record with a `generalCall` must have one. (RaftCore versions after 1.64.0) |
| `devInfoJson` | object | yes | Device information and binary format description — see [devInfoJson](#devinfojson) |

### Example (minimal)

```jsonc
"ADXL313": {
    "addresses": "0x1d,0x53",
    "deviceType": "ADXL313",
    "detectionValues": "0x00=0b1010110100011101",
    "initValues": "0x2d0c=;0x310a=",
    "pollInfo": { "c": "0x32=r6", "i": 100, "s": 3 },
    "scanPriority": "high",
    "devInfoJson": { /* see below */ }
}
```

---

### Hardware type ID schemes

`hwTypeId` is `"<scheme>:<value>"`: the scheme is `[a-z][a-z0-9-]{0,15}`, the value one or more printable ASCII characters other than space, 64 characters at most in all. RaftCore checks only this syntax and compares IDs exactly; each scheme defines one canonical form for its values, used by its records and by its hook when it looks an ID up. A new identification hook adds its scheme here.

| Scheme | Hook | Canonical value | Example |
|-|-|-|-|
| `rsao` | Axiom `RSAOSysMod` (the RSAO WHOAMI response, register 0x00) | `0x` and 4 upper-case hex digits | `rsao:0x0122` |

A record with an `hwTypeId` can be supplied by a [device type file](DeviceManagerSettings#device-type-file) like any other: a hook that looks IDs up with `getRecordByHwTypeId()` (as the RSAO hook does) then identifies devices of that type with no firmware change.

### Hardware probe effects

An identification hook probes devices that no record identified, so its probe can reach any chip - including one that has a record which isn't compiled into that unit. `hwProbeEffects` records what each scheme's probe does to the device, keyed by scheme (the same names as in `hwTypeId`):

```json
"hwProbeEffects": { "rsao": { "effect": "none", "basis": "bench", "note": "lone 0x99 + 9-byte read: no register changed" } }
```

| Field | Values | Meaning |
|-|-|-|
| `effect` (required) | `none`, `readEffect`, `changes`, `unknown` | `readEffect`: the read clears a flag or pops data (transient); `changes`: the probe changes the device's state |
| `basis` | `bench`, `datasheet`, `source`, `inferred` | How it was found |
| `note` | string | What the probe does, and the evidence |

RaftCore checks the field (the build and the device type file loader refuse a malformed one) but doesn't keep it: nothing in the firmware reads it, so it costs no flash. It is read by tooling, e.g. to keep a hook's addresses away from chips its probe changes. For the `rsao` scheme the probe is a lone `0x99` followed by a 9-byte read (Axiom's `devdocs/rsao-probe-safety-and-address-selection-plan.md`). From RaftCore 1.61.0.

## Detection Values

The `detectionValues` string tells the system how to identify a device after it has been found to be present at an address. Full syntax is documented in [I2C Device Identification and Polling — Detection](I2CDeviceIdentificationAndPolling#detection-record-format).

Key formats:

| Pattern | Meaning | Example |
|---------|---------|---------|
| `regAddr=expectedValue` | Write register address, read and compare | `0x0f=0x69,0x6a,0x6c` |
| `regAddr=0bBITMASK` | Binary mask (`X` = don't care) | `0x0c=0b100001100000XXXX` |
| multiple `&`-separated | All must match | `0x010F=0xEB&0x0110=0xAA` |
| `regAddr=pNNN` | Write, then pause NNN ms (nothing read or checked) | `0x00FF=p25` |
| `=pNNN` | Pause NNN ms (between steps) | `=p250` |
| empty string `""` | No detection — accept any device that responds at this address | |

The expected value must start with `0x` (hex) or `0b` (binary). A value without a prefix, such as `0x86=A005`, is rejected and the record never matches; earlier firmware silently treated it as "match any device".

Two more forms:

| Pattern | Meaning | Example |
|---------|---------|---------|
| `regAddr=rN` | Read N bytes and compare nothing (the device must answer) | `0x89=p10&=r6` |
| `...:crc8w` (suffix) | Each 2-byte word read must be followed by a valid Sensirion CRC-8 (poly 0x31, init 0xFF) - turns a serial-number read into a strong check | `0x3682=p1&=0bXXXXXXXXXXXXXXXXXXXXXXXX:crc8w` |

Steps run in order and detection stops at the first step that doesn't match. A NACK counts as "doesn't match"; any other bus error stops identification of that device for now (it is retried later), rather than trying weaker records.

The [grammar section](#command-string-grammar) below lists what the build reports.

Records at the same address are tried in order (runtime-added records first, then the order of the JSON files) and **the first match wins**, so a record with empty or weak detection must come after more specific records that share its address.

---

## Init Values

The `initValues` string is a `&`-separated list of I2C write (and optional read/pause) operations run once after a device has been identified.

| Pattern | Meaning | Example |
|---------|---------|---------|
| `regDataHex=` | Write hex bytes (register + data) | `0x1048` writes 0x48 to register 0x10 |
| `regDataHex=rN` | Write, then read N bytes (discarded, unless the record has [`initCode`](#computed-init-values-initcode), which uses them) | `0x00=r1` clears interrupt by reading |
| `regDataHex=pNNN` | Write, then pause NNN milliseconds | `0x1080=p100` |
| `=pNNN` | Pause NNN milliseconds | `=p250` |
| `;` or `&` separator | Separates operations | `0x2d0c=;0x310a=` |

Each operation is split at its **first** `=`: the bytes to write go before it, and only a read (`rN`) and/or pause (`pNNN`) may follow it. Data written after the `=` is not sent — `0x10=0x60` writes only `0x10` (to write both, use `0x1060`); the build reports this as `InitValueNotWritten`. A `0b…` value after the `=` is a number of bytes to read, not data (`InitBinaryIsReadCount`). Write a pause as `=pNNN`; a bare `pNNN` (no `=`) is also a pause (it used to be sent as data bytes) and is reported as `BarePause`.

Operations are executed in order. During a pause the bus task waits for the specified duration, so the bus is not accessed. The results of init operations are not checked.

### Computed init values (`initCode`)

Some devices need a setting that is **calculated from values read from that device**, usually its factory calibration. The BME680 and BME690 are examples: the gas heater set-point (`res_heat_0`) depends on each unit's calibration. A record does this with value slots and `initCode`:

```json
"initValues": "0xe0b6=p10&0xeb=r4&0x00=r3&0x7201&0x5a{heat}&0x7110",
"initCode": {
    "n": "bme680_heater",
    "c": "int g2=buf[0]|(buf[1]<<8);if(g2>32767){g2=g2-65536;} ... init.heat=3.4*(v5*(4.0/(4.0+rhr))*(1.0/(1.0+rhv*0.002))-25.0);"
}
```

- **Value slots:** `{name}` in an init step's write bytes is one byte written with a computed value: `0x5a{heat}` writes register 0x5A. A slot must be on a byte boundary, and the name is a letter or `_` followed by letters, digits or `_`. Slots are only allowed in `initValues` (`BadPlaceholder` otherwise).
- **Guards:** `{?name}` at the start of an init step makes the step conditional: it is done only if the computed value isn't 0, and otherwise skipped entirely (nothing written or read, no pause). Use it to write a setting only when it differs from what the device holds, for example one stored in the device's non-volatile memory. Guards are only allowed in `initValues`, at the start of a step (`BadPlaceholder` otherwise).
- **`initCode`:** `c` is written in the [pseudocode language](#pseudocode-language) of custom decode. `buf` holds the bytes read (`rN`) by the init steps so far, in order; here `0xeb=r4` then `0x00=r3` give 7 bytes. A byte not read yet reads as 0. The code assigns `init.<name>` for each slot and guard. A slot value is written as one byte, limited to 0-255; a fractional value is truncated.
- **When:** the values are computed before the first step with a slot or guard, and again before a later one if more bytes have been read since. So a later step can use a value from a later read: the VL53L0X record reads a register, writes it back changed, reads its SPAD information and then writes the SPAD map computed from it. At each computation the code runs whole, so a value from a later read is computed from zeros at the earlier steps, and isn't used until its own step. If the values can't be computed (for example a read step was NACKed, so too few bytes were read), init fails and identification is tried again later. Before RaftCore 1.65.0 the values were computed only once, from the bytes read before the first step with a slot or guard.
- **Build:** the generator compiles `initCode` into the firmware with the record. A slot or guard with no `initCode`, or one whose value `initCode` doesn't assign, stops the build. `initCode` without slots or guards gives a warning.
- **Device type files:** in firmware with the code interpreter (`RAFT_RUNTIME_DECODE_CODE`, see [Runtime decoding](#runtime-decoding)), a type file record's own `initCode` is run on the device; it must compute every slot and guard the record uses. Otherwise init code must be compiled in: a type file record may use slots and guards only when it overrides a compiled record of the same key whose `initCode` computes them, and the override then uses the firmware's code (`initCode` in the type file isn't used). Otherwise the record is rejected.

The SCD30 record uses a guard. Its measurement interval is stored in the sensor's non-volatile memory, so init reads it and writes it only if it differs:

```json
"initValues": "0xd100=p5&=r3&=p5&0x4600=p5&=r3&0x0010000081=p10&{?setInterval}0x46000002e3=p10",
"initCode": {
    "n": "scd30_settings",
    "c": "int iv=(buf[3]<<8)|buf[4];init.setInterval=0;if(iv!=2){init.setInterval=1;}"
}
```

See [`devdocs/computed-init-values.md`](https://github.com/robdobsn/RaftCore/blob/main/devdocs/computed-init-values.md).

---

## Command String Grammar

`detectionValues`, `initValues` and `pollInfo.c` are parsed by one grammar (RaftCore `DeviceTypeGrammar`, with a matching copy in the build script). Problems are reported with the position in the string, at build time for compiled records and when a record is added at runtime. In this release they are reported, not rejected: a **warning** means the string is used as before but probably doesn't do what it appears to; an **error** means the string can't be used as written - a detection string with an error never matches, and an init or poll step with an error is left out.

| Issue | Kind | Meaning |
|---|---|---|
| `NotHex` | error | Write bytes that aren't hex (or `0x` with no digits) |
| `MultipleEquals` | error | More than one `=` in a step |
| `BadCheck` | error | A detection value that isn't `0x…`, `0b…`, `rN` or a pause |
| `BadValue` | error | A poll value that isn't `rN`, `r{…}`, `0x…`, `0b…` or a pause |
| `BadReadLength` | error | `rN` with N missing, 0 or above 65535 |
| `BadReadExpr` | error | An `r{…}` that doesn't parse, isn't closed or has no `:max` |
| `ReadExprNotAllowed` | error | `r{…}` outside a poll string |
| `CrcLength` | error | `:crc8w` on a check whose length isn't a multiple of 3 |
| `BadPause` | error | A pause over 65535 ms |
| `BadPlaceholder` | error | A `{name}` value slot or `{?name}` guard outside `initValues`, unclosed or unnamed; a slot not on a byte boundary, or a guard not at the start of a step - see [Computed init values](#computed-init-values-initcode) |
| `OddHex` | warning | An odd number of hex digits (the last digit is lost; its byte is 0) |
| `BarePause` | warning | `pNN` without `=` (now a pause) |
| `InitValueNotWritten` | warning | An init value `0x…` (not written) |
| `InitBinaryIsReadCount` | warning | An init value `0b…` (a number of bytes to read) |
| `InitValueIgnored` | warning | An init value that isn't `rN` or `pNN` |
| `MixedCheckLengths` | warning | Detection alternatives of different lengths (only the first length is read) |
| `BinaryNotWholeBytes` | warning | A `0b…` value that isn't a whole number of bytes |

`scripts/check_device_type_grammar.py <catalogue.json>...` reports these for whole catalogues.


## Poll Info

The `pollInfo` object describes how and when to read data from the device. It must be a JSON object — a compact `"c=...&i=..."` string is not supported (the device would never be polled).

| Field | Type | Description |
|-------|------|-------------|
| `c` | string | Poll command string — see [Poll Command Format](#poll-command-format) |
| `i` | number | Poll interval in **milliseconds** — see [Poll Interval Units](#poll-interval-units) |
| `s` | number | Number of poll results to retain in the device's buffer. Each poll result may itself decode to several samples |
| `crc` | object | Poll-response integrity checking — see [Poll Response Integrity](#poll-response-integrity) |


The poll bus speed is a choice for the board, not part of the record: set it with DevMan [`typeSettings`](DeviceManagerSettings#typesettings) (`busHz`, `busHzSlots`) or [`devconfig`](DeviceManagerRESTAPI#5-devmandevconfig). `pollInfo.busHz`, `h`, `busHzSlots` and `hSlots` are no longer used, and the build and the type file loader warn about a record that has them. `typeSettings` can also set the poll interval, samples kept, sample rate and scan priority for a board, in place of the record's defaults.

### Poll Interval Units

`pollInfo.i` is in **milliseconds**. This is the only interval in the record format expressed in milliseconds.

RaftCore parses it in exactly one place, `DeviceTypeRecords::getPollInfo()`, which scales it to the microseconds used everywhere else at runtime:

```cpp
// RaftCore/components/core/DeviceTypes/DeviceTypeRecords.cpp
pollingInfo.numPollResultsToStore = pollInfo.getLong("s", 0);
pollingInfo.pollIntervalUs        = pollInfo.getLong("i", 0) * 1000;
```

> **`i` means different things in two places.** The `i` inside an [Action Map](#action-maps) entry is in **microseconds**, because it is applied straight to `setDevicePollIntervalUs()` with no scaling. The two are not interchangeable.
>
> | Location | Units | Applied by |
> |----------|-------|------------|
> | `pollInfo.i` | **milliseconds** | `DeviceTypeRecords::getPollInfo()`, scaled `× 1000` |
> | `actions[].map.<value>.i` | **microseconds** | `DeviceManager` `devconfig` handler, verbatim |
>
> A device declaring both must express the same interval in each unit. `RoboticalVCP` defaults to 100 SPS with `"pollInfo": { "i": 125 }` and `"map": { "100": { "i": 125000 } }` — both are 125 ms.

`s` has the same meaning in both locations (it sets `numPollResultsToStore` either way), so `i` is the only key whose units depend on where it appears.

### Poll Response Integrity

A device whose responses carry a CRC trailer declares it with a `crc` object inside `pollInfo`.
Absent — or with an unrecognised `t` — polling behaves exactly as it did before.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `t` | string | — | Checksum type. Only `"crc16ccitt"` is recognised (CRC-16/CCITT-FALSE: poly `0x1021`, init `0xFFFF`, MSB-first, no reflection, no final XOR) |
| `trailer` | number | 3 | Bytes appended after the declared response length, as `[seq][crcHi][crcLo]` |
| `reread` | string | — | Hex bytes to write to request a re-send of the previous response. **Without this, `retries` is forced to 0** — there is nothing to retry with, so a bad response is detected and dropped |
| `retries` | number | 1 | Re-read attempts before dropping the response |
| `recover` | string | — | Hex bytes written after `recoverAfter` consecutive dropped responses, to nudge a device that has stopped producing valid data |
| `recoverAfter` | number | 0 | Consecutive drops before `recover` is sent. 0 disables. Forced to 0 if `recover` is absent |

```json
"pollInfo": {
    "c": "0x21=r135",
    "i": 125,
    "s": 8,
    "crc": {
        "t": "crc16ccitt",
        "trailer": 3,
        "reread": "0x22",
        "retries": 1,
        "recover": "0x6004ff9c",
        "recoverAfter": 40
    }
}
```

**The CRC covers the declared response length plus the sequence byte**, so the master reads
`declaredLen + trailer` bytes. The slave zero-pads to the declared length, so that length does
not depend on how many bytes the master chooses to clock.

> **The read length grows; `resp.b` does not.** The trailer is stripped once validated, so the
> stored poll result stays the size it was before the CRC was added. In the example above the
> read is `r135` while `devInfoJson.resp.b` remains `132` — `135 = 132 + 3`. Getting this
> backwards produces a decode that is off by three bytes on every sample.

> **The init value must be `0xFFFF`.** With init `0x0000` an all-zero response computes to CRC
> `0x0000` and passes — so a silent slave, or a bus held low, would read as valid data. Zero
> padding is a normal part of every response here.

The `recover` backstop exists for a specific failure: an RSAO that resets stays in its
bootloader indefinitely, because the master only sends `START_APP` during detection. The
bootloader answers polls from shared code but knows no application opcodes and emits no
trailer, so every poll fails CRC forever. Writing `START_APP` recovers it. The mechanism is
device-agnostic — the record supplies the bytes.


### Poll Command Format

The `c` string contains one or more `&`-separated write/read operations:

| Pattern | Meaning | Example |
|---------|---------|---------|
| `regAddr=rN` | Write register address, read N bytes | `0x32=r6` |
| `=rN` | Read N bytes without writing first | `=r7` |
| `regDataHex=` | Write only (no read) | `0x0000` |
| `regAddr=r{expr}` | Variable-length read based on a previous result | `0x3e=r{$0.w12:mask0FFF*2:max240}` |

Variable-length read expressions (used for FIFO devices like LSM6DS3):
- `$0` — reference data from the first read in this poll cycle  
- `.w12` — extract a 12-bit word  
- `:mask0FFF` — AND mask  
- `*2` — multiply  
- `:max240` — cap the result at 240

---

## devInfoJson

The `devInfoJson` object is the heart of the device type record. It provides metadata for display, the binary response format for decoding, and definitions of writable actions.

### Top-Level Fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `name` | string | Human-readable device name | `"Robotical Servo"` |
| `desc` | string | Short description | `"6-Axis IMU"` |
| `manu` | string | Manufacturer name | `"ST"` |
| `type` | string | A copy of the device type key, kept for clients that identify devices by it. It should equal the key (the build warns otherwise); two older records differ (`AdafruitGamepad` has `"Gamepad"`, `RoboticalThermocoupleAmp` has `"Thermocouple"`). New client code should use `deviceTypeKey` from `devman/typeinfo` | `"LSM6DS3"` |
| `clas` | string[] | Device class tags for categorisation | `["ACC","GYRO"]` |
| `resp` | object | Poll response format — see [Response Format (`resp`)](#response-format-resp) |
| `actions` | object[] | Writable action definitions — see [Actions](#actions) |

### Device Class Tags (`clas`)

Classes are short uppercase strings used by clients to categorise devices. Known values observed in the codebase:

| Tag | Meaning | Tag | Meaning |
|-----|---------|-----|---------|
| `ACC` | Accelerometer | `GYRO` | Gyroscope |
| `DIST` | Distance / ToF | `LGHT` | Light / ALS |
| `PROX` | Proximity | `TEMP` | Temperature |
| `RH` | Relative humidity | `PRES` | Pressure |
| `HRM` | Heart-rate / pulse-ox | `ANG` | Angle encoder |
| `TCH` | Capacitive touch | `BTN` | Button |
| `ROT` | Rotary encoder | `PIX` | LED pixels |
| `SRVO` | Servo motor | `PUMP` | Water pump |
| `FRCE` | Force sensor | `GAME` | Gamepad |
| `SOIL` | Soil moisture sensor | `BTHM` | BTHome BLE device |

---

## Response Format (`resp`)

The `resp` object describes the binary format of the polled data. It is used both for code-generation (C++ decode functions, MicroPython decoders) and for runtime JavaScript decoding.

### `resp` Top-Level Fields

| Field | Type | Description |
|-------|------|-------------|
| `b` | number | **Total expected bytes** in one poll response (excluding the 2-byte timestamp prepended during storage). Must match the sum of bytes implied by the poll command. Validated at build time. |
| `a` | object[] | **Attribute array** — ordered list of fields within the binary response. See [Attribute Fields](#attribute-fields). |
| `c` | object | **Custom decode function** — used instead of the attribute array for complex / variable-length data (e.g. FIFO). See [Custom Decode](#custom-decode-c). |
| `us` | number | **Microseconds between consecutive samples** when the device produces multi-sample data (e.g. FIFO). Used by clients to reconstruct per-sample timestamps. |

### Decoding Pipeline

For **simple (non-custom) responses**, each attribute in `a` is decoded sequentially from the binary buffer:

```
raw_value = read_from_buffer(type, endianness)    // using "t"
raw_value ^= xor_mask                             // if "x" present
raw_value &= and_mask                             // if "m" present (unsigned); or mask+sign-extend (signed)
if sign_bit set: raw_value = sign_subtract - raw_value  // if "sb"/"ss" present
raw_value = shift(raw_value)                       // if "s" present
output_value = raw_value / divisor                 // if "d" present
output_value += add_offset                         // if "a" present
```

When a **custom decode** (`c`) is present, the attribute array `a` defines the *output* schema (names, types, units) but the decoding logic comes from the pseudocode in `c.c`. The pseudocode stores *raw* values; `d` and `a` are applied afterwards by whoever reads the field (raftjs, RaftROS, `DeviceManager::getBusDeviceNamedValue`), so custom code must not scale values itself.

### Field table (`pollFieldDescs`)

The generated `AttrFieldDesc` table gives each field's name, offset, type and the `divisor`/`addend` **still to be applied** to the value in the decoded struct: `1`/`0` for a standard decode (already applied while decoding), the attribute's `d`/`a` for a custom decode. C++ readers always apply the table's divisor and addend and get physical units either way.

---

## Attribute Fields

Each element in the `resp.a` array describes one decoded value from the poll response.

| Field | Key | Type | Required | Description |
|-------|-----|------|----------|-------------|
| **Name** | `n` | string | yes | Attribute name used in JSON output and struct fields. E.g. `"ax"`, `"temperature"` |
| **Type** | `t` | string | yes | Binary encoding using Python `struct` module format codes — see [Type Codes](#type-codes) |
| **Position** | `at` | number or number[] | no | Absolute byte offset (0-based) from the start of the poll data. If omitted, attributes are read sequentially. An array of positions indicates non-contiguous bytes that should be assembled into the value. |
| **Units** | `u` | string | no | Physical unit string. May contain HTML entities like `&deg;` for °. E.g. `"g"`, `"mm"`, `"&deg;/s"` |
| **Range** | `r` | number[] | no | Expected value range `[min, max]`. Used for display scaling and validation |
| **XOR mask** | `x` | string/number | no | Hex XOR bit mask applied before any other operation. E.g. `"0x04"` inverts a specific bit |
| **AND mask** | `m` | string/number | no | Hex AND bit mask to extract bits from the raw value. For signed types, sign-extension is applied using the mask's MSB. E.g. `"0x1fff"` extracts 13 bits |
| **Bit shift** | `s` | number | no | Right-shift the value by this many bits (positive = right, negative = left). Applied after masking, as a logical shift of the value taken as 32-bit unsigned (as raftjs does). E.g. `2` shifts right by 2. Note: C++ decoders generated by RaftCore before 2026-10-13 shifted in the opposite direction |
| **Sign bit** | `sb` | number | no | Position (0-based) of the sign bit for manual sign handling. Used when the raw type is unsigned but the value is logically signed |
| **Sign subtract** | `ss` | number | no | Value to subtract the raw value from when the sign bit is set: `result = ss - raw`. If absent, standard two's complement from `sb` is used |
| **Divisor** | `d` | number | no | Divide the (masked, shifted) value by this to get physical units. E.g. `8192` for ±4g accel at 16-bit. A negative divisor negates the value |
| **Add offset** | `a` | number | no | Value added *after* division. E.g. `-50` for AHT20 temperature (raw/5242.88 - 50), `25` for temperature offset, `42.5` for LPS25 temp |
| **Multiplier** | `mul` | number | no | Multiply before encoding (used primarily in actions) |
| **Subtract** | `sub` | number | no | Subtract before multiplying (used primarily in actions) |
| **Format** | `f` | string | no | Display format string (printf-style). See [Format Strings](#format-strings) |
| **Output type** | `o` | string | no | Semantic type of the decoded output: `"float"`, `"uint8"`, `"uint16"`, `"uint32"`, `"uint64"`, `"int8"`, `"int16"`, `"int32"`, `"bool"`, `"double"`. Used for struct generation and JSON typing |
| **Visible** | `v` | bool/number | no | Whether the attribute is visible in the UI (default: true) |
| **Visible in series** | `vs` | bool/number | no | Whether to show in time-series graphs (default: true). Set to `false` for status bytes |
| **Visible in info** | `vf` | bool/number | no | Whether to show in device info panel |
| **Valid-from tag** | `vft` | string | no | Name of another attribute whose value determines whether this attribute's value is valid. E.g. `"valid"` — if the `valid` attribute is false, this attribute's value should be treated as invalid |
| **Lookup table** | `lut` | object[] | no | Array of `{"r":"range","v":value}` objects mapping values to output values, applied last (after `m`, `s`, `d` and `a`) to the value rounded to an integer. `r` is a value, a list (`"1,2,3"`) or a range (`"0x20-0x30"`); the first row that matches gives the value; a row with `"r":""` is the default for values no row matches (without one, an unmatched value is kept). Applied the same way by raftjs and by the firmware's generated decoder (so in DataLogger, RaftROS and named values) |
| **Value labels** | `vl` | object | no | Display text for enumerated values, keyed by the decoded value as a string: `{"0":"unknown","1":"OK","2":"low"}`. Display only - the value stays numeric in the data, charts, devbin, RaftROS and the firmware. See [Value and bit labels](#value-and-bit-labels) |
| **Bit labels** | `bl` | object | no | Display text for flag bits, keyed by bit mask: `{"0x04":"VL","0x10":"HD"}`; a `"0"` entry labels a value of 0, and an empty label ignores its bits. Display only. See [Value and bit labels](#value-and-bit-labels) |
| **Element labels** | `el` | string[] | no | For an [array attribute](#type-codes): a label for each element, e.g. band centre frequencies `["31.5","63","125"]`. Display only (raftjs) |
| **Element units** | `eu` | string | no | For an array attribute: the units of the element axis, e.g. `"Hz"` (`u` stays the units of the values). Display only |
| **Visual type** | `vt` | string | no | The raftjs dashboard visualizer for the attribute, e.g. `"imu"`, `"angle"`, `"thermal"`. See [Visualizer hints](#visualizer-hints) |
| **Visualizer options** | `vo` | object | no | Options for the `vt` visualizer, e.g. `{"mag":["x","y","z"]}`. See [Visualizer hints](#visualizer-hints) |
| **Visual group** | `vg` | string | no | Attributes with the same `vg` share a timeline chart in the raftjs dashboard. Without `vg`, a device with more than 6 traces gets a chart per value units |

### Value and bit labels

`vl` and `bl` give a value display text in raftjs (the device panel's value table and the chart tooltips). They don't change the value: it stays numeric in stored samples, charts, CSV copies, devbin, RaftROS and the firmware's decoder, so adding labels never changes the data.

- **`vl` (value labels):** the label for the decoded value (after `m`, `s`, `d`, `a` and `lut`), keyed by the value as a string. A value with no entry shows as the formatted number and `(?)`, e.g. `5 (?)`, so a new state is still visible.
- **`bl` (bit labels):** the labels of the bits that are set, space separated, in mask order. A mask can cover more than one bit (all must be set). Set bits with no label are added as hex: `VL +0x80`. An empty label (`"0x40":""`) ignores its bits - for a configuration bit that is always set. A value of 0, or one with only ignored bits set, shows the `"0"` entry's label, or `-`.
- **Both:** `vl` takes precedence.
- **An enumerated field inside a byte** (e.g. a 4-bit code in bits 6:3 beside flag bits): add a second attribute on the same byte (`at`) that extracts it with `m` and `s`, and give that one `vl` - as the VL53L0X record's `rangeStatus`.

```json
{"n":"status","t":"B","f":"02x","o":"uint8","vs":false,
 "bl":{"0x01":"RI","0x02":"VH","0x04":"VL","0x08":"VR","0x10":"HD","0x20":"SC","0x40":""}}
```

A MAX17048 status of `0x5c` then shows as `VL VR HD`, and the usual `0x40` (EnVr, the voltage-reset alert enable, a setting) as `-`.

### Visualizer hints

`vt` and `vo` choose and set up a specialised view in the raftjs example dashboard; the firmware passes them through unchanged. Each visualizer scores every attribute (or action) and the highest score wins: a matching `vt` always wins, and some visualizers have a fallback rule, used when no record names them, so older records still get a view. Visualizers that show a whole device (`imu`, `hrm`, `colour`) appear once, on one attribute.

| `vt` | On | Chosen without `vt` when | `vo` keys |
|-|-|-|-|
| `spectrum` | attribute | an array attribute with `el` | - |
| `lightspectrum` | attribute | - | `extraAttrs` |
| `colour` | attribute | the device has `red`, `green` and `blue` (on `red`) | `green`, `blue`, `clear`, `lux`, `cct` (attribute names) |
| `thermal` | attribute | an array attribute of a `TCAM` device | `ambientAttr`, `flipX`, `flipY` |
| `zonegrid` (or `heatmap`) | attribute | an array attribute with a `resolution` such as `"8x8"` | `gridAttr`, `statusAttr`, `validStatus`, `invert`, `flipX`, `flipY` |
| `diststrip` | attribute | - | `layout`, `noValue`, `maxValue`, `validAttr` |
| `touchstrip` | attribute | - | `sizeAttr`, `noValue`, `posMax`, `sizeMax`, `numChannels` |
| `hrm` | attribute | an `HRM` device (on its first attribute) | `redAttr`, `irAttr`, `greenAttr` |
| `imu` | attribute | the device has `ax`/`ay`/`az`, `gx`/`gy`/`gz` or `mx`/`my`/`mz` (or `x`/`y`/`z` in µT or gauss) | `accel`, `gyro`, `mag`: each three attribute names, for other names |
| `angle` | attribute | an `ANG` device's attribute in degrees | `magnet`, `tooWeak`, `tooStrong` (attribute names, for magnet status) |
| `ledgrid` | action | `f` is `LEDPIX` | - |
| `stacklight` | action | `f` is `STACKLIGHT` | - |
| `vcpcal` | action | - | - |

```json
{"n":"angle","t":">H","u":"degrees","vt":"angle",
 "vo":{"magnet":"magnet","tooWeak":"tooWeak","tooStrong":"tooStrong"}}
```

(The AS5600 record, shortened.) In the dashboard, an array attribute of more than 10 elements starts collapsed in the value table. The visualizer list is in raftjs `examples/dashboard/src/visualizers/index.ts`; `angle`, `imu` and `thermal` are in raftjs versions after 2.11.0.

### Type Codes

Type codes follow the Python `struct` module convention:

| Code | C Type | Size | Signed | Endianness |
|------|--------|------|--------|------------|
| `B` | `uint8_t` | 1 | no | — |
| `b` | `int8_t` | 1 | yes | — |
| `>H` | `uint16_t` | 2 | no | big-endian |
| `<H` | `uint16_t` | 2 | no | little-endian |
| `>h` | `int16_t` | 2 | yes | big-endian |
| `<h` | `int16_t` | 2 | yes | little-endian |
| `>I` | `uint32_t` | 4 | no | big-endian |
| `<I` | `uint32_t` | 4 | no | little-endian |
| `>i` | `int32_t` | 4 | yes | big-endian |
| `<i` | `int32_t` | 4 | yes | little-endian |
| `>Q` | `uint64_t` | 8 | no | big-endian |
| `<Q` | `uint64_t` | 8 | no | little-endian |
| `>q` | `int64_t` | 8 | yes | big-endian |
| `<q` | `int64_t` | 8 | yes | little-endian |
| `>f` | `float` | 4 | — | big-endian |
| `<f` | `float` | 4 | — | little-endian |

A single character without `>` or `<` prefix (e.g. `B`, `b`) implies native byte order (single byte types are endianness-agnostic). Multi-character type strings like `"BBBB"` are used in actions to indicate multiple consecutive bytes.

**Array attributes.** A count gives an attribute several consecutive values of the type: a `[N]` suffix (`"<h[64]"`, `"B[9]"`) or a count before the code (`"3H"`) - both together multiply. The decoded struct has an array field of that many elements (e.g. the AMG8833's 64 pixel temperatures, `"t":"<h[64]"`). An array attribute can't have a list of positions (`at`). The [DataLogger](DataLogger#column-layout) logs a CSV column per element, `<name>[i]`. raftjs keeps at most 50,000 values of an array attribute's history (whole samples, and always the latest), so a large array keeps fewer samples than a scalar attribute (raftjs after 2.11.0). (For `s`, a string, the count is its length in bytes and it is one value.)

### Format Strings

The `f` field uses printf-style specifiers for display:

| Format | Meaning | Example output |
|--------|---------|----------------|
| `"d"` | Decimal integer | `42` |
| `".2f"` | Float, 2 decimal places | `1.23` |
| `".1f"` | Float, 1 decimal place | `45.6` |
| `"3.2f"` | Float, min 3 wide, 2 decimals | ` 1.23` |
| `"x"` | Hexadecimal | `ff` |
| `"02x"` | Hex, zero-padded to 2 digits | `0a` |
| `"04x"` | Hex, zero-padded to 4 digits | `00ff` |
| `"b"` | Boolean (0 if 0, else 1) | `1` |
| `"5d"` | Decimal, min 5 wide | `  123` |
| `"6d"` | Decimal, min 6 wide | `   456` |

---

## Decoding Examples

### Simple Accelerometer (ADXL313)

```json
"resp": {
    "b": 6,
    "a": [
        { "n": "ax", "t": "<h", "u": "g", "r": [-4.0, 4.0], "d": 1024, "f": ".2f", "o": "float" },
        { "n": "ay", "t": "<h", "u": "g", "r": [-4.0, 4.0], "d": 1024, "f": ".2f", "o": "float" },
        { "n": "az", "t": "<h", "u": "g", "r": [-4.0, 4.0], "d": 1024, "f": ".2f", "o": "float" }
    ]
}
```

6 bytes are read. Three consecutive little-endian signed 16-bit values are extracted. Each is divided by 1024 to yield a value in units of g.

### Masked and Shifted Bits (CAP1203 Touch Sensor)

```json
{ "n": "A", "at": 1, "t": "B", "r": [0, 1], "m": "0x01", "s": 0, "f": "b", "o": "bool" },
{ "n": "B", "at": 1, "t": "B", "r": [0, 1], "m": "0x02", "s": 1, "f": "b", "o": "bool" },
{ "n": "C", "at": 1, "t": "B", "r": [0, 1], "m": "0x04", "s": 2, "f": "b", "o": "bool" }
```

All three attributes read from absolute position 1 (`at: 1`) in the buffer. Each applies a different AND mask to extract individual touch-pad bits, then right-shifts to produce a 0/1 boolean.

### Sign Bit Handling (MCP9808 Temperature)

```json
{ "n": "temperature", "t": ">H", "u": "&deg;C", "r": [-40,125],
  "m": "0x1fff", "d": 16, "sb": 12, "ss": 4096, "f": "3.2f", "o": "float" }
```

A big-endian unsigned 16-bit value is read. The lower 13 bits are extracted via mask `0x1fff`. If bit 12 is set (sign bit), the result is computed as `4096 - raw`. Finally divided by 16 to give °C.

### XOR Mask (M5 Encoder Button)

```json
{ "n": "press", "t": "<H", "u": "", "r": [0, 1],
  "x": "0x01", "m": "0x01", "f": "b", "o": "bool" }
```

The raw value is XORed with `0x01` (inverting the LSB), then masked with `0x01` to extract a single boolean. This handles active-low logic.

### Overlapping Fields (AHT20 Humidity/Temperature)

```json
{ "n": "humidity",    "t": ">I", "u": "%",     "m": "0xfffff000", "s": 12,
  "d": 10485.76, "f": "3.1f", "o": "float" },
{ "n": "temperature", "at": 2, "t": ">I", "u": "&deg;C", "m": "0x000fffff",
  "d": 5242.88,  "a": -50,    "f": "3.2f", "o": "float" }
```

The AHT20 packs 20-bit humidity and 20-bit temperature across bytes 1–5 (byte 0 is status). The humidity attribute extracts the upper 20 bits via mask and right-shift. The temperature attribute uses `at: 2` to position at byte 2, extracts the lower 20 bits, divides, and adds -50 offset.

### Absolute Position with Pressure Sensor (LPS25)

```json
{ "n": "pressure",    "at": 0, "t": "<I", "u": "hPa", "r": [260,1260],
  "s": 8,  "d": 4096,  "f": "4.2f", "o": "float" },
{ "n": "temperature", "at": 4, "t": "<h", "u": "&deg;C", "r": [-30,105],
  "d": 480, "a": 42.5, "f": "3.2f", "o": "float" }
```

The pressure reading spans bytes 0–3 as a little-endian 32-bit unsigned integer, right-shifted by 8 bits (effectively reading 3 bytes as a 24-bit value), then divided by 4096. Temperature at byte offset 4 is a signed 16-bit value divided by 480, then offset by +42.5.

---

## Custom Decode (`c`)

For devices that produce variable-length or multi-sample data (e.g. FIFO buffers), simple sequential attribute extraction is insufficient. The `c` field provides a pseudocode program that is transpiled to C++ at build time and to JavaScript at runtime.

### `c` Fields

| Field | Type | Description |
|-------|------|-------------|
| `n` | string | Function name (used for the generated C++ function) |
| `c` | string | Pseudocode body |
| `j` | string | (Optional) JavaScript implementation — if absent, `c` is transpiled to JS |

### Pseudocode Language

The pseudocode is a simplified C-like language:

| Construct | Meaning |
|-----------|---------|
| `buf[i]` | Access byte `i` of the raw poll-response buffer |
| `out.fieldName` | Assign to an output attribute (name must match an entry in `a`) |
| `next;` | Emit the current output record and advance to the next sample. A program with no `next;` gets one appended, so a single-sample decode needs none |
| `int x = ...;` | Declare a local integer |
| `while(cond){...}` | Loop |
| `if(cond){...}` | Conditional |
| Standard C operators | `<<`, `>>`, `&`, `|`, `%`, `+`, `-`, `*`, `<`, `>`, `<=`, `>=`, `==`, `!=` |

The code is translated to C++ and compiled into the firmware, so it may use only these: `buf`, `out.<attribute>` (an attribute of the record), variables it declares (`int`, `float` or an integer type name such as `uint16_t`, also usable as a cast), `if`/`else`/`while`/`next`/`return`, numbers and operators. Function calls, other names and characters outside the language are reported by the build (`DECODE CODE WARNING`). A record from a [git source](DeviceTypeSources#git-sources) with such code is rejected.

### Example: MAX30101 FIFO

```json
"c": {
    "n": "max30101_fifo",
    "c": "int N=(buf[0]+32-buf[2])%32;int k=3;int i=0;while(i<N){out.Red=(buf[k]<<16)|(buf[k+1]<<8)|buf[k+2];out.IR=(buf[k+3]<<16)|(buf[k+4]<<8)|buf[k+5];k+=6;i++;next;}"
}
```

This reads the FIFO write and read pointers from `buf[0]` and `buf[2]`, calculates the number of available samples `N`, then iterates through the FIFO data assembling 3-byte (18-bit) Red and IR readings. Each `next;` statement emits one decoded sample.

### Example: LSM6DS3 FIFO

```json
"c": {
    "n": "lsm6ds_fifo",
    "c": "int W=((buf[1]&0x0F)<<8)|buf[0];int P=((buf[3]&0x03)<<8)|buf[2];int skip=(6-P%6)%6;int N=(W-skip)/6;int maxN=(240-skip*2)/12;if(N>maxN){N=maxN;}if(N<1){N=0;}int k=4+skip*2;int i=0;while(i<N){out.gx=(buf[k+1]<<8)|buf[k];...k+=12;i++;next;}"
}
```

Reads the FIFO word count and pattern register, calculates alignment skip, then iterates through 12-byte sample groups (6 × 16-bit words: gx, gy, gz, ax, ay, az).

### Automatic Sign Extension in Custom Decode

When a custom decode function uses `out.fieldName = (buf[k+1]<<8)|buf[k]`, the assembled value is unsigned (0–65535). If the corresponding attribute in `resp.a` has a signed underlying type (e.g. `"t":"<h"` for signed int16) and a float output type (`"o":"float"`), the code generator (`DecodeGenerator.py`) automatically inserts sign-extension code after each `next;` statement:

```cpp
if (pOut->gx >= 32768.0f) pOut->gx -= 65536.0f;
```

This converts unsigned 16-bit values to their signed equivalents before the divisor/addend pipeline is applied. The pseudocode itself does not need to handle sign extension — it is inferred from the attribute metadata at build time.

Only values in the upper half of the unsigned range are converted, so the code can also produce a negative value itself, e.g. `pres=-pres` (the CaliPile record), which is left as it is. raftjs, which runs the same decode code in the browser and Node, applies the same rule to each element of a signed attribute, including 32-bit types. Before raftjs versions after 2.12.0 it converted again a value that was already negative (−17 became −65553), and got 32-bit values wrong.

### Inter-Sample Time (`us`)

When `us` is present (e.g. `"us": 9615` for ~104 Hz), it gives the nominal time in microseconds between consecutive decoded samples within a single poll result. This allows clients to reconstruct per-sample timestamps for multi-sample data. The poll-level timestamp gives the time of the overall read; individual sample timestamps are computed as:

```
sample_time[i] = poll_timestamp - (N - 1 - i) * us
```

---

## Actions

The `actions` array defines commands that can be sent to the device. Each action describes a writable parameter with its encoding, range, and optional value mapping.

### Action Fields

| Field | Key | Type | Required | Description |
|-------|-----|------|----------|-------------|
| **Name** | `n` | string | yes | Action identifier. Names starting with `_conf.` are configuration actions (e.g. `_conf.rate`) |
| **Type** | `t` | string | no | Encoding type (same Python struct codes as attributes). Multi-byte types like `"BBBB"` for 4-byte payloads. Omitted for simple write-only commands |
| **Write prefix** | `w` | string | yes* | Hex bytes prepended to the encoded value and sent as an I2C write. E.g. `"0001"` writes to register 0x00 sub-register 0x01 |
| **Write zero suffix** | `wz` | string | no | Hex bytes appended after the encoded value |
| **Check bytes** | `crc` | string | no | `"crc8w"`: a Sensirion CRC-8 (polynomial 0x31, initial value 0xFF) after each 2-byte word of the encoded value, as Sensirion sensors require for command arguments. The value must be whole words. Needs raftjs with action CRC support |
| **Range** | `r` | number[] | no | Valid value range `[min, max]` |
| **Default** | `d` | number | no | Default value |
| **Multiplier** | `mul` | number | no | Multiply the input value by this before encoding |
| **Subtract** | `sub` | number | no | Subtract this from the input value before multiplying |
| **Format** | `f` | string | no | Display format. `"LEDPIX"` activates LED pixel grid rendering |
| **Description** | `desc` | string | no | Human-readable description shown in UI |
| **Value map** | `map` | object | no | Discrete value mapping — see [Action Maps](#action-maps) |
| **LED grid width** | `NX` | number | no | Number of pixels in X dimension (for `LEDPIX` format) |
| **LED grid height** | `NY` | number | no | Number of pixels in Y dimension (for `LEDPIX` format) |
| **Concatenate** | `concat` | boolean | no | If `false`, send each pixel individually. If `true`, concatenate all values into one command |
| **Visual type** | `vt` | string | no | The raftjs dashboard visualizer for the action: `ledgrid`, `stacklight` or `vcpcal`. See [Visualizer hints](#visualizer-hints) |

\* `w` can be omitted for map-only actions where each map entry provides the full write data.

### Action Encoding

For a numeric action, the value sent to the device is computed as:

```
encoded_value = (input_value - sub) * mul
i2c_write = w + encode(encoded_value, t) + wz
                                   # with crc8w: each 2-byte word of encode(...) followed by its CRC
```

The entire hex string is sent via the `cmdraw` REST API as an I2C write to the device's bus and address.

### Action Maps

When `map` is present, the action has discrete selectable values. Each key is a display value and each value is either:

- A **hex string** — bytes to write directly  
- An **object** with `w` (hex string), and optionally `i` (polling interval in **microseconds** — note this differs from `pollInfo.i`, which is milliseconds; see [Poll Interval Units](#poll-interval-units)), `s` (number of poll results to retain) and `h` (bus speed Hz override). In a `_conf.rate` map, `w` may be left out: the rate then only sets the polling. Use this for a device whose sample rate is how often it is read, such as a CO2 sensor that measures on its own schedule (the SCD30 and STCC4 records)

#### Example: LSM6DS3 Sample Rate Configuration

```json
{
    "n": "_conf.rate",
    "t": "B",
    "r": [12.5, 416],
    "d": 104,
    "desc": "Sensor ODR (Hz)",
    "map": {
        "12.5": { "w": "0a00&1018&111C&0630&0700&0a0E", "i": 100000, "s": 5 },
        "104":  { "w": "0a00&1048&114C&0630&0700&0a26", "i": 50000,  "s": 20 },
        "416":  { "w": "0a00&1068&116C&06c0&0700&0a36", "i": 15000,  "s": 50 }
    }
}
```

When the user selects 104 Hz:
1. The `w` value `"0a00&1048&114C&0630&0700&0a26"` is split on `&` into six I2C writes
2. The polling interval is set to 50000 µs (50 ms)
3. The sample buffer depth is set to 20

### LED Pixel Actions

Actions with `"f": "LEDPIX"` control LED pixel arrays:

```json
{
    "n": "pixels",
    "t": "BBBB",                    // 4 bytes per pixel (e.g. index, R, G, B)
    "w": "71",                      // Write prefix
    "f": "LEDPIX",
    "NX": 10,                       // 10 pixels wide
    "NY": 1,                        // 1 pixel tall
    "concat": false,                // Send each pixel individually
    "r": [0, 255]                   // Per-channel range
}
```

### Simple Write Actions

Actions without a type or value simply write the prefix bytes:

```json
{ "n": "off", "w": "78" }
```

This sends a single byte `0x78` to the device (e.g. "all LEDs off" command).

---

## Complete Example: VL53L4CD (ToF Distance Sensor)

```json
"VL53L4CD": {
    "_notes": "ToF distance sensor with range 0-1.3m",
    "addresses": "0x29",
    "deviceType": "VL53L4CD",
    "detectionValues": "0x010F=0xEB&0x0110=0xAA",
    "initValues": "0x0065A0&0x006E0F&0x006F89&0x007200&0x007300&0x007400&0x007500&0x008740",
    "pollInfo": {
        "c": "0x008601=&0x0089=r1&0x0096=r2",
        "i": 200,
        "s": 1
    },
    "scanPriority": "high",
    "devInfoJson": {
        "name": "VL53L4CD",
        "desc": "ToF",
        "manu": "ST",
        "type": "VL53L4CD",
        "clas": ["DIST"],
        "resp": {
            "b": 3,
            "a": [
                {
                    "n": "valid",
                    "t": "B",
                    "r": [0, 1],
                    "m": "0x04",
                    "x": "0x04",
                    "s": 2,
                    "f": "b",
                    "o": "bool",
                    "vs": false
                },
                {
                    "n": "dist",
                    "t": ">H",
                    "u": "mm",
                    "r": [0, 65535],
                    "f": "3d",
                    "o": "uint16",
                    "vft": "valid"
                }
            ]
        }
    }
}
```

**Detection**: Write 0x01,0x0F → expect 0xEB; then write 0x01,0x10 → expect 0xAA.

**Polling**: Three operations per poll cycle:  
1. Write `0x00,0x86,0x01` (clear interrupt)  
2. Read 1 byte from register `0x00,0x89` (range status)  
3. Read 2 bytes from register `0x00,0x96` (distance)

**Decoding** (3 bytes total):  
- Byte 0: XOR with 0x04, AND with 0x04, right-shift by 2 → `valid` boolean (hidden from graphs via `vs: false`)  
- Bytes 1–2: big-endian uint16 → `dist` in mm (only valid when `valid` is true, via `vft`)

---

## Build-Time Processing

The selected records (see [Selecting Device Types](DeviceTypeSources)) are processed by `ProcessDevTypeJsonToC.py` during the build. This script delegates to `DecodeGenerator.py` (struct and decode function generation) and `PseudocodeHandler.py` (pseudocode transpilation):

1. **Validation**: The `b` field is cross-checked against the byte count implied by the `pollInfo.c` command string  
2. **Struct generation**: A C struct is generated for each device type from the `resp.a` attributes  
3. **Decode function generation**: Either standard attribute extraction or custom pseudocode is transpiled to C++ lambda functions. For custom decode, sign extension is automatically inserted for attributes with signed types (see [Automatic Sign Extension](#automatic-sign-extension-in-custom-decode)).  
4. **Generated data**: Device type records are emitted into generated `.h` files — a static record array plus `const` strings, field tables and scan-priority lists  

The generated decode function signature:

```cpp
uint32_t decode(const uint8_t* pBuf, uint32_t bufLen, void* pStructOut,
                uint32_t structOutSize, uint16_t maxRecCount,
                RaftBusDeviceDecodeState& decodeState);
```

Returns the number of decoded records.

### Runtime decoding

A record with no compiled decoder - a new record from a [device type file](DeviceTypeSources), an override whose response layout differs from the compiled record's, or a record registered by firmware code - is decoded on the device from its `resp` attribute list, when the firmware is built with runtime decoding (`RAFT_RUNTIME_DECODE`, on by default - see [SysTypes](SysTypes)). The runtime decoder gives the same struct layout, field descriptions and values as the build's generated decoder (RaftCore's `test_runtime_decoder` checks every record against its compiled decoder), so DataLogger, RaftROS and named values work for these records too.

- **Custom decode code** (`resp.c`) is run by the code interpreter, in firmware built with `RAFT_RUNTIME_DECODE_CODE` as well (off by default). It gives what the build's compiled code gives: the code means what it means in C++ (32-bit `int` and `float`, a literal such as `16.0` is a `double`). Without the interpreter such a record has no on-device decoder: raftjs and the WebUI decode its data; DataLogger CSV, RaftROS and named values don't.
- **Init code** (`initCode`) in a type file record is run by the same interpreter (see [Computed init values](#computed-init-values-initcode)).
- Code the interpreter doesn't accept (function calls, undeclared names, `?:`) is refused, and the record has no on-device decoder. A loop that doesn't end is stopped.
- **When the decoder is made:** by default when a device of the type is first identified, so only the types present use memory for one (about 1 KB each); the record is checked when it is added. A record with custom decode code gets its decoder when it is added. See `typeTable` `runtimeDecoders` and `maxDecoderBytes` in [DeviceManager Settings](DeviceManagerSettings#typetable).
- `devman/typeinfo` reports where a record's decoder comes from: `"decoder": "compiled"`, `"runtime"`, `"runtimePending"` (it will be made when a device of the type is identified), `"runtimeFailed"` (it couldn't be made - `decoderProblem` says why) or `"none"`.
- At most `RAFT_RUNTIME_DECODE_MAX_DECODERS` (default 64) types have runtime decoders.
- An attribute list position given as a list (`"at": [3, 0]`) assembles those bytes into the value.

---

## JavaScript / TypeScript Usage

The raftjs library (`RaftDeviceInfo.ts`) defines TypeScript interfaces that mirror the JSON format:

- `DeviceTypeInfo` — top-level devInfoJson  
- `DeviceTypePollRespMetadata` — the `resp` object  
- `DeviceTypeAttribute` — each element of `resp.a`  
- `DeviceTypeAction` — each element of `actions`  
- `CustomFunctionDefinition` — the `resp.c` custom decode object  

Device type information is fetched at runtime via the `/devman/typeinfo` REST endpoint. The JavaScript client uses `resp.a` to decode binary poll data received over BLE or WebSocket, and uses `actions` to render control UIs and send commands back to devices.

---

## See Also

- [I2C Device Identification and Polling](I2CDeviceIdentificationAndPolling) — detection, init, and polling mechanics
- [Device Data Publishing](DeviceDataPublishing) — how decoded data is published
- [Device Manager REST API](DeviceManagerRESTAPI) — runtime configuration endpoints
- [Device Manager Settings](DeviceManagerSettings) — system configuration
