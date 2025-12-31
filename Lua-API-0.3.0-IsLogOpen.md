# IsLogOpen

**Category:** [[Logging Functions|Lua-API-0.3.0-Logging]]

```lua
world.IsLogOpen()
```

Checks whether a log file is currently open for writing.

## Returns

**boolean**: True if a log file is open, false otherwise

## Example

```lua
if not IsLogOpen() then
    OpenLog("session.log")
end
WriteLog("This will work now\n")

```

## See Also

[[OpenLog|Lua-API-0.3.0-OpenLog]], [[CloseLog|Lua-API-0.3.0-CloseLog]]

---

*Source: `world_logging.cpp` line 133*