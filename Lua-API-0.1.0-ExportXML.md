# ExportXML

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.ExportXML(flags, comment)
```

Exports triggers, aliases, timers, and variables to an XML string.
Useful for sharing configurations or backing up automation items.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `flags` | number, optional | Bitmask of item types to export: - 1: triggers - 2: aliases - 4: timers - 8: macros - 16: variables - 32: colours - 64: keypad - 128: printing Default: all (255) |
| `comment` | string, optional | Comment to include in XML header |

## Returns

**string**: XML string containing the exported items

## Example

```lua
-- Export all automation items
local xml = ExportXML()
local file = io.open("backup.xml", "w")
file:write(xml)
file:close()

-- Export only triggers and aliases
local xml = ExportXML(1 + 2, "Combat automation v1.0")

-- Export triggers for sharing
local triggers_only = ExportXML(1, "Trigger pack by MyName")

```

## See Also

[[ImportXML|Lua-API-0.1.0-ImportXML]]

---

*Source: `world_utilities.cpp` line 1042*