# ImportXML

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.ImportXML(xml_string)
```

Imports triggers, aliases, timers, and variables from an XML string.
Useful for migrating automation from existing MUSHclient files or
sharing configurations between worlds.

Note: Does NOT import world configuration options (name, server, port, etc.)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `xml_string` | string | XML content in MUSHclient format |

## Returns

**number**: Number of items imported (triggers + aliases + timers + variables)
  Returns -1 if XML is invalid or parsing fails.

## Example

```lua
-- Import from file
local file = io.open("my_triggers.xml", "r")
if file then
    local xml = file:read("*all")
    file:close()
    local count = ImportXML(xml)
    Note("Imported " .. count .. " items")
end

-- Import inline XML
local xml = [[
<triggers>
  <trigger name="hp_warning" match="HP: (\d+)" ...>
  </trigger>
</triggers>
]]
ImportXML(xml)

```

## See Also

[[ExportXML|Lua-API-0.3.0-ExportXML]]

---

*Source: `world_utilities.cpp` line 996*