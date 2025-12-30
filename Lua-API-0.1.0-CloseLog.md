# CloseLog

**Category:** [[Logging Functions|Lua-API-0.1.0-Logging]]

```lua
world.CloseLog()
```

Closes the currently open log file and flushes any buffered data to disk.
Safe to call even if no log file is open.

## Returns

**number**: Error code:
  - eOK (0): Success (or no log was open)

## Example

```lua
-- Close the log when done
CloseLog()

```

## See Also

[[OpenLog|Lua-API-0.1.0-OpenLog]], [[FlushLog|Lua-API-0.1.0-FlushLog]], [[IsLogOpen|Lua-API-0.1.0-IsLogOpen]]

---

*Source: `world_logging.cpp` line 52*