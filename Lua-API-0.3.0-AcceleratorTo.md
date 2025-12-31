# AcceleratorTo

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.AcceleratorTo(key_string, script, send_to)
```

Registers a keyboard accelerator (hotkey) that executes a script.
The script is routed to the specified destination type.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `key_string` | string | Key combination (e.g., "Ctrl+A", "F1", "PageUp") Format: [Ctrl+][Alt+][Shift+]Key Valid keys: A-Z, 0-9, F1-F12, PageUp, PageDown, Home, End, Insert, Delete |
| `script` | string | Script or command to execute when key is pressed |
| `send_to` | number | Destination for the script: - sendto.world (0): Send to MUD - sendto.command (1): Put in command window - sendto.output (2): Display in output - sendto.status (3): Show in status line - sendto.notepad (4): Send to notepad - sendto.script (12): Execute as Lua script - sendto.scriptaliasafteraliases (14): Execute after alias processing |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eBadParameter (30): Invalid key string

## Example

```lua
-- Run a Lua function when F5 is pressed
AcceleratorTo("F5", "myHealFunction()", sendto.script)

-- Send "look" to MUD when Ctrl+L is pressed
AcceleratorTo("Ctrl+L", "look", sendto.world)

-- Complex key combination
AcceleratorTo("Ctrl+Shift+S", "saveState()", sendto.script)

```

## See Also

[[Accelerator|Lua-API-0.3.0-Accelerator]], [[AcceleratorList|Lua-API-0.3.0-AcceleratorList]]

---

*Source: `world_utilities.cpp` line 623*