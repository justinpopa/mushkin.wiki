# IsAlias

**Category:** [[Alias Functions|Lua-API-0.3.0-Aliases]]

```lua
world.IsAlias(name)
```

Checks whether an alias with the given name exists in the current world.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the alias to check |

## Returns

**number**: Error code:
  - eOK (0): Alias exists
  - eAliasNotFound: No alias with this name

## Example

```lua
if IsAlias("heal") == eOK then
    Note("Heal alias is defined")
else
    Note("Heal alias not found")
end

```

## See Also

[[AddAlias|Lua-API-0.3.0-AddAlias]], [[GetAlias|Lua-API-0.3.0-GetAlias]], [[GetAliasList|Lua-API-0.3.0-GetAliasList]]

---

*Source: `world_aliases.cpp` line 198*