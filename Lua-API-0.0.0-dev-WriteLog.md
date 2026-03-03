# WriteLog

**Category:** [[Logging Functions|Lua-API-0.0.0-dev-Logging]]

```lua
world.WriteLog(message)
```

Writes a custom message to the currently open log file. The message is
written exactly as provided, without any automatic newlines or formatting.
Include "\n" in your message if you want a line break.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `message` | string | Text to write to the log file |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eLogFileNotOpen (30020): No log file is open

## Example

```lua
WriteLog("=== Combat Started ===\n")
WriteLog("Target: " .. target_name .. "\n")

```

## See Also

[[OpenLog|Lua-API-0.0.0-dev-OpenLog]], [[FlushLog|Lua-API-0.0.0-dev-FlushLog]], [[CloseLog|Lua-API-0.0.0-dev-CloseLog]]

---

*Source: `world_logging.cpp` line 75*