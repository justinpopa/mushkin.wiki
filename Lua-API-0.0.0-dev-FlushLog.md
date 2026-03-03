# FlushLog

**Category:** [[Logging Functions|Lua-API-0.0.0-dev-Logging]]

```lua
world.FlushLog()
```

Flushes any buffered log data to disk immediately. Normally log data is
buffered for performance; use this to ensure data is written before a
potential crash or when you need to read the log file from another program.

## Returns

**number**: Error code:
  - eOK (0): Success
  - eLogFileNotOpen (30020): No log file is open

## Example

```lua
-- Ensure critical event is saved
WriteLog("CRITICAL: Player died!\n")
FlushLog()

```

## See Also

[[OpenLog|Lua-API-0.0.0-dev-OpenLog]], [[WriteLog|Lua-API-0.0.0-dev-WriteLog]], [[CloseLog|Lua-API-0.0.0-dev-CloseLog]]

---

*Source: `world_logging.cpp` line 101*