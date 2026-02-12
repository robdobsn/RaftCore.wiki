# MotorControl SysMod and MotorController Device

## Overview
The MotorControl SysMod (and underlying MotorController device) provide multi-axis motor control capabilities with support for various motion modes, speed control, endstop monitoring, and motion patterns. It interfaces with motor hardware either directly or through a bus and provides a comprehensive REST API and JSON command format for motion control.

## Features
- **Multiple Motion Modes**: Absolute, relative, velocity, proportionate, and step-based motion
- **Flexible Speed Control**: Percentage, units per second, steps per second, or units per minute
- **Motion Pipeline**: Queue multiple moves for smooth continuous motion
- **Ramped Motion**: Acceleration and deceleration profile execution across multiple motion blocks
- **Endstop Support**: Hardware limit switch monitoring and handling
- **Out-of-Bounds Actions**: Configurable behavior for moves exceeding axis limits
- **Homing Operations**: Support for homing sequences and patterns
- **Motion Tracking**: Track motion completion with tracking indices
- **Immediate Execution**: Stop and clear queue for emergency moves
- **Pattern Support**: Predefined motion patterns (e.g., homing-seek-center)

## Configuration

The MotorController is configured as a device in the DeviceManager. Example configuration:

```json
{
  "DevMan": {
    "devices": [
      {
        "name": "MotorController",
        "type": "MotorControl",
        "bus": "SerialBus1",
        "enable": "true"
      }
    ]
  }
}
```

## REST API - Sending Commands

Commands are sent to the MotorController using the DeviceManager's `/devman/cmdjson` endpoint with JSON payloads.

### Command Format

```
GET /devman/cmdjson?body={...}
```

**Important Notes:**
- The JSON payload is passed via the `body` parameter (not `json`)
- The device is specified **inside** the JSON payload using the `device` field
- The `body` parameter value should be URL-encoded when it contains special characters
- The device name should match the configured device name (e.g., `"MotorControl"`)

**Example:**
```
GET /devman/cmdjson?body={"device":"MotorControl","cmd":"motion","mode":"abs","pos":[50,50],"speed":75}
```

In practice, URL-encode the JSON:
```
GET /devman/cmdjson?body=%7B%22device%22%3A%22MotorControl%22%2C%22cmd%22%3A%22motion%22%2C%22mode%22%3A%22abs%22%2C%22pos%22%3A%5B50%2C50%5D%2C%22speed%22%3A75%7D
```

## Motion Command (`motion`)

Send motion commands to control motor movement.

### Motion Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `device` | string | Device name (must match configured device, e.g., `"MotorControl"`) |
| `cmd` | string | Must be `"motion"` |
| `mode` | string | Motion mode (see Motion Modes below). Default: `"abs"` |
| `pos` | array | Position array for position modes: `[axis0, axis1, axis2, ...]`. Use `null` for unspecified axes |
| `vel` | array | Velocity array for velocity modes: `[axis0, axis1, axis2, ...]`. Use `null` for unspecified axes |
| `speed` | number/string | Speed specification (see Speed Control below) |
| `motorCurrent` | number | Motor current as percentage of max (0 = use default) |
| `nosplit` | boolean | Prevent splitting move into smaller blocks. Default: `false` |
| `homing` | boolean | Flag indicating this is a homing move. Default: `false` |
| `more` | boolean | Hint that more moves are coming (optimization). Default: `false` |
| `outOfBounds` | string | Out-of-bounds action: `"allow"`, `"clamp"`, or `"discard"` |
| `imm` | boolean | Immediate execution (stop, clear queue, then execute). Default: `false` |
| `idx` | number | Motion tracking index for completion tracking |
| `endstops` | object | Endstop configuration (see Endstops section) |

### Motion Modes

| Mode | Description |
|------|-------------|
| `"abs"` | Absolute position in units (cartesian coordinates, default) |
| `"rel"` | Relative position in units (cartesian coordinates) |
| `"abs-steps"` | Absolute position in steps (bypasses kinematics) |
| `"rel-steps"` | Relative position in steps (bypasses kinematics) |
| `"vel"` | Velocity in units per second |
| `"vel-steps"` | Velocity in steps per second |
| `"prop-abs"` | Proportionate absolute (0-1 mapping to axis min/max) |
| `"prop-rel"` | Proportionate relative |

### Speed Control

The `speed` parameter accepts multiple formats:

#### Numeric (Percentage)
```json
{"speed": 50}  // 50% of maximum configured speed
```

#### String Formats

| Format | Description | Example |
|--------|-------------|---------|
| Numeric | Percentage (0-100) | `"50"` = 50% |
| `"Npc"` or `"Npercent"` | Explicit percentage | `"80pc"` = 80% |
| `"Nups"` or `"Nunitsps"` | Units per second | `"10ups"` = 10 units/sec |
| `"Nupm"` or `"Nunitspm"` | Units per minute | `"600upm"` = 10 units/sec |
| `"Nmmps"` | Millimeters per second | `"5mmps"` = 5 mm/sec |
| `"Nmmpm"` | Millimeters per minute | `"300mmpm"` = 5 mm/sec |
| `"Nsps"` | Steps per second | `"1000sps"` = 1000 steps/sec |

**Notes:**
- Speed is automatically capped at the configured maximum for safety
- Empty string defaults to 100% of configured maximum
- For cartesian modes (abs, rel, vel), speed is in units/sec
- For step modes (abs-steps, rel-steps, vel-steps), speed is in steps/sec

### Examples

#### Absolute Position Move
Move to absolute position with 3 axes at 75% speed:
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "mode": "abs",
  "pos": [100.0, 50.0, 25.0],
  "speed": 75
}
```

#### Relative Position Move
Move relative to current position:
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "mode": "rel",
  "pos": [10.0, -5.0, null],
  "speed": "20ups"
}
```
*Note: Third axis not specified (null) - will not move*

#### Velocity Mode
Continuous motion at specified velocity:
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "mode": "vel",
  "vel": [50.0, 0, 0],
  "speed": "100mmps"
}
```

#### Step-Based Absolute Move
Move to absolute step position (bypasses kinematics):
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "mode": "abs-steps",
  "pos": [1000, 2000, 1500],
  "speed": "500sps"
}
```

#### Immediate Emergency Stop and Move
Stop all motion, clear queue, then execute move:
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "mode": "abs",
  "pos": [0, 0, 0],
  "imm": true,
  "speed": 100
}
```

#### Move with Out-of-Bounds Clamping
Constrain move to valid axis limits:
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "mode": "abs",
  "pos": [150.0, 75.0, 30.0],
  "outOfBounds": "clamp",
  "speed": 50
}
```

#### Homing Move with Endstop
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "mode": "rel",
  "pos": [-200.0, null, null],
  "homing": true,
  "endstops": {"0": "min"},
  "speed": "5ups"
}
```

#### Queued Moves with Tracking
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "mode": "abs",
  "pos": [50, 50, 0],
  "speed": 80,
  "more": true,
  "idx": 1
}
```
*Use `more: true` to optimize pipeline when sending multiple sequential moves*

## Stop Command (`stop`)

Immediately stop all motor motion and optionally disable motors.

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `device` | string | Device name (must match configured device, e.g., `"MotorControl"`) |
| `cmd` | string | Must be `"stop"` |
| `disableMotors` | boolean | Disable motors after stopping. Default: `false` |

### Example

```json
{
  "device": "MotorControl",
  "cmd": "stop",
  "disableMotors": true
}
```

## Set Origin Command (`setOrigin`)

Set the current position as the origin (0, 0, 0, ...).

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `device` | string | Device name (must match configured device, e.g., `"MotorControl"`) |
| `cmd` | string | Must be `"setOrigin"` |

### Example

```json
{
  "device": "MotorControl",
  "cmd": "setOrigin"
}
```

## Max Current Command (`maxCurrent`)

Set the maximum motor current for a specific axis.

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `device` | string | Device name (must match configured device, e.g., `"MotorControl"`) |
| `cmd` | string | Must be `"maxCurrent"` |
| `axisIdx` | number | Zero-based axis index |
| `maxCurrentA` | number | Maximum current in amperes |

### Example

```json
{
  "device": "MotorControl",
  "cmd": "maxCurrent",
  "axisIdx": 0,
  "maxCurrentA": 1.5
}
```

## Motor Off Timer Command (`offAfter`)

Configure motors to automatically disable after a specified time following motion completion.

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `device` | string | Device name (must match configured device, e.g., `"MotorControl"`) |
| `cmd` | string | Must be `"offAfter"` |
| `offAfterS` | number | Time in seconds to keep motors on after move completes |

### Example

```json
{
  "device": "MotorControl",
  "cmd": "offAfter",
  "offAfterS": 5.0
}
```

## Motion Pattern Commands

### Start Pattern (`startPattern`)

Start a predefined motion pattern.

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `device` | string | Device name (must match configured device, e.g., `"MotorControl"`) |
| `cmd` | string | Must be `"startPattern"` |
| `pattern` | string | Pattern name (e.g., `"homing-seek-center"`) |
| `forMs` | number | Run time in milliseconds (0 = run indefinitely) |

#### Example

```json
{
  "device": "MotorControl",
  "cmd": "startPattern",
  "pattern": "homing-seek-center",
  "forMs": 30000
}
```

### Stop Pattern (`stopPattern`)

Stop the currently running motion pattern.

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `device` | string | Device name (must match configured device, e.g., `"MotorControl"`) |
| `cmd` | string | Must be `"stopPattern"` |

#### Example

```json
{
  "device": "MotorControl",
  "cmd": "stopPattern"
}
```

## Endstops

The `endstops` parameter configures which endstops to check during motion.

### Format

```json
{
  "endstops": {
    "axisIndex": "min|max|all"
  }
}
```

### Examples

Check minimum endstop on axis 0:
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "endstops": {"0": "min"}
}
```

Check maximum endstop on axis 1:
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "endstops": {"1": "max"}
}
```

Check both endstops on axis 2:
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "endstops": {"2": "all"}
}
```

Multiple axes:
```json
{
  "device": "MotorControl",
  "cmd": "motion",
  "endstops": {
    "0": "min",
    "1": "max",
    "2": "all"
  }
}
```

## Out-of-Bounds Actions

When a motion command specifies a position outside the configured axis limits, the controller can take different actions:

| Action | Description |
|--------|-------------|
| `"allow"` or `"ok"` | Allow motion beyond limits (use with caution) |
| `"clamp"` or `"constrain"` | Clamp position to the nearest valid limit |
| `"discard"` or `"reject"` | Reject the entire motion command |
| *not specified* | Use default from SysType configuration |

## Status and Data Access

### Get Data JSON

The MotorController publishes status data through the DeviceManager. Access via:

```
GET /devman/devdata?name=MotorController
```

**Response includes:**
- Current position for each axis (in units)
- Step counts for each axis
- Busy status (whether motion is in progress)
- Paused status
- Endstop states

### Named Value Access

Individual values can be accessed through the DeviceManager's named value interface:

| Parameter | Description | Example |
|-----------|-------------|---------|
| `0pos`, `1pos`, `2pos` | Position of axis 0, 1, 2 in units | `0pos` → 45.5 |
| `0min`, `1min`, `2min` | Minimum endstop triggered on axis | `0min` → 1.0 (triggered) |
| `0max`, `1max`, `2max` | Maximum endstop triggered on axis | `1max` → 0.0 (not triggered) |
| `0steps`, `1steps`, `2steps` | Total step count for axis | `0steps` → 10000 |
| `x`, `y`, `z` | Legacy position access for axes 0, 1, 2 | `x` → 45.5 |
| `b` | Busy status | `b` → 1.0 (busy) |

## Return Codes

Motion commands return the following result codes:

| Code | Description |
|------|-------------|
| `RAFT_OK` | Motion successfully added to pipeline |
| `RAFT_BUSY` | Motion pipeline is full (try again later) |
| `RAFT_INVALID_DATA` | Geometry not configured |
| `RAFT_INVALID_OPERATION` | Homing required before motion |
| `RAFT_CANNOT_START` | No movement would result from command |
| `RAFT_NOT_IMPLEMENTED` | Command not supported |

## Best Practices

### Pipeline Management
- Use `more: true` when queuing multiple moves for better performance
- Monitor pipeline status to avoid RAFT_BUSY errors
- Use motion tracking indices (`idx`) to track move completion

### Speed Control
- Start with percentage-based speeds for initial testing
- Use units/sec for predictable cartesian motion
- Use steps/sec for fine control in step-based modes
- All speeds are capped at configured maximums for safety

### Safety
- Always configure appropriate axis limits in the SysType
- Use `outOfBounds: "clamp"` for user-controlled motion
- Set `offAfter` to disable motors when idle to reduce power and heat
- Use `imm: true` sparingly - only for emergency stops

### Homing
- Use `homing: true` flag with endstop configuration
- Consider implementing homing patterns for complex sequences
- Verify endstop functionality before relying on homing

### Optimization
- Avoid setting `nosplit: true` unless necessary (reduces smoothness)
- Use appropriate motion modes (step modes bypass kinematics overhead)
- Queue moves in batches with `more: true` for continuous paths

## Integration with DeviceManager

The MotorController integrates with the DeviceManager for:
- **Device Data Publishing**: Status published via devjson/devbin topics
- **Change Detection**: Hash-based change detection using step counts and status flags
- **Binary Protocol**: Efficient binary status messages (31 bytes)
- **Type Records**: Schema-based device type information

For more information about device integration, see [Device Manager SysMod](RaftDeviceManagerSysMod).

## See Also
- [Device Manager SysMod](RaftDeviceManagerSysMod)
- [Device Data Publishing](DeviceDataPublishing)
- [Raft API List](RaftFullAPIList)
