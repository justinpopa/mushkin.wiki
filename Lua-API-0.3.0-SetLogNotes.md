# SetLogNotes

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.SetLogNotes(enable)
```

Enables or disables notes logging.
When enabled, Note(), ColourNote(), etc. output is written to the log file.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `enable` | boolean, optional | true to enable, false to disable. Default: true |

## Example

```lua
-- Include script output in log
SetLogNotes(true)

-- Exclude script output from log
SetLogNotes(false)

```

## See Also

[[GetLogNotes|Lua-API-0.3.0-GetLogNotes]], [[SetLogInput|Lua-API-0.3.0-SetLogInput]], [[SetLogOutput|Lua-API-0.3.0-SetLogOutput]]

---

*Source: `world_utilities.cpp` line 2988*