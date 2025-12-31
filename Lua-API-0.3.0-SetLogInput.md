# SetLogInput

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.SetLogInput(enable)
```

Enables or disables input logging.
When enabled, commands you send are written to the log file.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `enable` | boolean, optional | true to enable, false to disable. Default: true |

## Example

```lua
-- Enable logging of commands
SetLogInput(true)

-- Disable command logging for privacy
SetLogInput(false)
Send(password)
SetLogInput(true)

```

## See Also

[[GetLogInput|Lua-API-0.3.0-GetLogInput]], [[SetLogOutput|Lua-API-0.3.0-SetLogOutput]], [[SetLogNotes|Lua-API-0.3.0-SetLogNotes]]

---

*Source: `world_utilities.cpp` line 2938*