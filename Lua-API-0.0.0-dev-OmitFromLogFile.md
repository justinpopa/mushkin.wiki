# OmitFromLogFile

**Category:** [[Logging Functions|Lua-API-0.0.0-dev-Logging]]

```lua
world.OmitFromLogFile()
```

Excludes the current line from the log file. When called from within a
trigger script, the line that fired the trigger will not be written to
the log even if logging is active. The flag is reset automatically after
the line is processed.

This is equivalent to setting the omit_from_log flag on a trigger, but
allows the decision to be made dynamically at script run time.

## Returns

**number**: Error code:
  - eOK (0): Always succeeds

## Example

```lua
-- Called from a trigger script to suppress logging of a password line
function OnPassword()
    OmitFromLogFile()
end

```

## See Also

[[OpenLog|Lua-API-0.0.0-dev-OpenLog]], [[WriteLog|Lua-API-0.0.0-dev-WriteLog]], [[CloseLog|Lua-API-0.0.0-dev-CloseLog]]

---

*Source: `world_logging.cpp` line 142*