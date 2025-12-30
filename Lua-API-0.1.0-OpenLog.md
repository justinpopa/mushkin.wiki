# OpenLog

**Category:** [[Logging Functions|Lua-API-0.1.0-Logging]]

```lua
world.OpenLog(filename, append)
```

Opens a log file for writing. If a log file is already open, it is closed
first. The log file can be used to record MUD output, notes, and custom
messages for later review.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `filename` | string | Path to the log file (optional, uses default if omitted) |
| `append` | boolean | If true, append to existing file; if false, overwrite (optional, defaults to false) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eLogFileNotOpen (30020): Failed to open file

## Example

```lua
-- Start logging to a new file
OpenLog("session.log", false)

```

```lua
-- Continue logging to existing file
OpenLog("combat.log", true)

```

## See Also

[[CloseLog|Lua-API-0.1.0-CloseLog]], [[WriteLog|Lua-API-0.1.0-WriteLog]], [[IsLogOpen|Lua-API-0.1.0-IsLogOpen]]

---

*Source: `world_logging.cpp` line 9*