# SetLogOutput

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.SetLogOutput(enable)
```

Enables or disables MUD output logging.
When enabled, lines received from the MUD are written to the log file.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `enable` | boolean, optional | true to enable, false to disable. Default: true |

## Example

```lua
-- Enable logging of MUD output
SetLogOutput(true)

-- Temporarily disable output logging
SetLogOutput(false)
-- ... spam section ...
SetLogOutput(true)

```

## See Also

[[GetLogOutput|Lua-API-0.3.0-GetLogOutput]], [[SetLogInput|Lua-API-0.3.0-SetLogInput]], [[SetLogNotes|Lua-API-0.3.0-SetLogNotes]]

---

*Source: `world_utilities.cpp` line 3036*