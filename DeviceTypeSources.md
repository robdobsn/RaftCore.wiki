# Selecting Device Types (DeviceTypeSources.json)

Device type records are kept **one file per record**: RaftCore's are in [`devtypes/records/`](https://github.com/robdobsn/RaftCore/tree/main/devtypes/records), as `<Key>.json`, for example `MCP9808.json`. Each file holds the record exactly as it appears under `"devTypes"` in a catalogue file (see [Device Type Record Format](DeviceTypeRecordFormat)). The file name is the device type key, and a `deviceType` field, if present, must equal it.

A project chooses the records compiled into its firmware with a `DeviceTypeSources.json` file in its SysType folders.

## Existing projects

Nothing changes for a project without a `DeviceTypeSources.json`:

- `DEV_TYPE_JSON_FILES` in `features.cmake` and `systypes/Common/DevTypes.json` / `systypes/<SysType>/DevTypes.json` work as before;
- `/devtypes/DeviceTypeRecords.json` still means "all RaftCore's records": with a RaftCore whose records are one file per record, it reads the `devtypes/records` folder;
- A `DEV_TYPE_JSON_FILES` entry can also be a folder of record files.

## DeviceTypeSources.json

Put it in `systypes/Common/` and/or `systypes/<SysType>/`. The SysType's file adds to Common's.

```json
{
    "sources": {
        "raftcore": { "builtin": true },
        "local": { "path": "devtypes" }
    },
    "builtin": {
        "include": ["raftcore:VL53L0X", "raftcore:MCP9808", "raftcore:TrillRing", "local:*"],
        "exclude": [],
        "policy": { "TrillRing": "disabled" }
    }
}
```

### `sources`

Each source is named, and the name is used in `include`:

| Source | Means |
|-|-|
| `{ "builtin": true }` | RaftCore's records, at the RaftCore version the build uses |
| `{ "path": "devtypes" }` | A folder of record files, a single record file (`devtypes/MySensor.json`), or a catalogue file (`{"devTypes": {...}}`). The path is relative to the `DeviceTypeSources.json` that names it |

Records from git repos (pinned to a tag or commit) are planned.

### `builtin`

The records compiled into the firmware:

- **`include`**: `"*"` (everything from every source), `"<source>:*"`, `"<source>:<key>"`, or a bare `"<key>"` (only when one source has it). The default is everything.
- **`exclude`**: the same forms, removed from what `include` selected.
- **`policy`**: `"enabled"`, `"disabled"` or `"disabledClaim"` for a selected record (as [`typePolicy`](DeviceManagerSettings#typepolicy)).

### Choosing between sources

- **A `path` source replaces** the same key from another source, with a build message, so a project changes a RaftCore record by putting its own copy in a local folder. Of two `path` sources, the later one wins.
- **The same key from two other sources** is an error, unless `include` names the source to use (e.g. `"raftcore:LSM6DS"`).
- **Naming a source** in `include` (`"raftcore:LSM6DS"`) takes the record from that source even if a local folder has one too.

### Order

Records are compiled in device type key order, whatever order they are listed in. At an address, records are tried in descending `identPriority`, then descending detection strength, then key order. So where the order between two records matters, give one of them an `identPriority`.

`DEV_TYPE_JSON_FILES` and `DevTypes.json` records still come after the selected records, in their files' order, and replace selected records with the same key, as before. With a `DeviceTypeSources.json`, select RaftCore's records there rather than with `/devtypes/...` in `DEV_TYPE_JSON_FILES` (the build stops if both are used).

## Build

The selection is resolved when the build is configured:

- An error, such as a key no source has, stops the build with a message naming it.
- Changing a selection file, or adding or changing a record file in a selected folder, re-runs it.

The build writes:

| File | Contents |
|-|-|
| `build/<SysType>/raft/DeviceTypeRecords.json` | The selected records, as one catalogue file (what the generator reads) |
| `build/<SysType>/raft/DeviceTypeSources.manifest.json` | For each record, its source, file and SHA-256 |

To check a selection without a full build:

```sh
python3 RaftCore/scripts/AssembleDeviceTypes.py --raftcore RaftCore \
    --select systypes/Common/DeviceTypeSources.json,systypes/Main/DeviceTypeSources.json \
    --out /tmp/DeviceTypeRecords.json --manifest /tmp/manifest.json
```

`--all` writes every RaftCore record as one catalogue file (also attached to each RaftCore release as `DeviceTypeRecords.json`). `--split <catalogue.json> --out-dir <folder>` splits a catalogue file into one file per record, keeping each record as written.

## Plan

See [`devdocs/device-type-record-management-plan.md`](https://github.com/robdobsn/RaftCore/blob/main/devdocs/device-type-record-management-plan.md) for the whole design, including:

- git sources with a lock file;
- runtime type files built from the same selection (a `typeFile` section) and uploaded with the raft CLI;
- builds with no compiled records.
