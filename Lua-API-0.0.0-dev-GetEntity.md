# GetEntity

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.GetEntity(name)
```

Returns the value of a custom MXP entity defined with SetEntity() or
via a <!ENTITY> definition received from the MUD server. Only custom
entities (not the built-in HTML entities) are accessible through this
function; use GetXMLEntity() for standard HTML entities.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Entity name (without & and ; delimiters) |

## Returns

**string**: Entity value, or empty string if not found

## Example

```lua
-- After MUD sends: <!ENTITY hp "150">
local hp = GetEntity("hp")
Note("Current HP: " .. hp)

```

## See Also

[[SetEntity|Lua-API-0.0.0-dev-SetEntity]], [[GetXMLEntity|Lua-API-0.0.0-dev-GetXMLEntity]]

---

*Source: `world_output.cpp` line 1491*