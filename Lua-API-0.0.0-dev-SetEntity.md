# SetEntity

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.SetEntity(name, value)
```

Defines or updates a custom MXP entity. The entity can then be used by
the MXP engine or retrieved with GetEntity(). Passing an empty string as
value removes the entity.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Entity name (without & and ; delimiters) |
| `value` | string | Entity value (empty string to delete the entity) |

## Example

```lua
-- Define a custom entity
SetEntity("myname", "Gandalf")
local name = GetEntity("myname")  -- Returns "Gandalf"

-- Delete the entity
SetEntity("myname", "")

```

## See Also

[[GetEntity|Lua-API-0.0.0-dev-GetEntity]], [[GetXMLEntity|Lua-API-0.0.0-dev-GetXMLEntity]]

---

*Source: `world_output.cpp` line 1563*