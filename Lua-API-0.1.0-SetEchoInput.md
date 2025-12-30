# SetEchoInput

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.SetEchoInput(enable)
```

Enables or disables input echoing.
When enabled, commands you type are displayed in the output window.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `enable` | boolean | true to enable input echo, false to disable |

## Example

```lua
-- Disable echo for password entry
SetEchoInput(false)
Send(password)
SetEchoInput(true)

```

## See Also

[[GetEchoInput|Lua-API-0.1.0-GetEchoInput]]

---

*Source: `world_utilities.cpp` line 2601*