# Accelerator

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.Accelerator(key_string, send_string)
```

Registers a keyboard accelerator that executes a command.
Convenience wrapper for AcceleratorTo with sendto.execute (12).
The command is executed as if typed by the user.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `key_string` | string | Key combination (e.g., "Ctrl+A", "F1", "PageUp") |
| `send_string` | string | Command to execute. Empty string removes the accelerator. |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eBadParameter (30): Invalid key string

## Example

```lua
-- Quick direction keys
Accelerator("Numpad8", "north")
Accelerator("Numpad2", "south")
Accelerator("Numpad4", "west")
Accelerator("Numpad6", "east")

-- Action shortcuts
Accelerator("F1", "look")
Accelerator("F2", "inventory")
Accelerator("F3", "score")

-- Remove an accelerator
Accelerator("F1", "")

```

## See Also

[[AcceleratorTo|Lua-API-0.3.0-AcceleratorTo]], [[AcceleratorList|Lua-API-0.3.0-AcceleratorList]]

---

*Source: `world_utilities.cpp` line 679*