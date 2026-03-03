# Help

**Category:** [[Command Functions|Lua-API-0.0.0-dev-Commands]]

```lua
world.Help(topic)
```

Show help for a topic. In the original MUSHclient this opened the help
viewer window to a specific topic page. Mushkin is a cross-platform
rewrite without a compiled help file, so this function is a stub that
returns eOK immediately.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `topic` | string | Help topic to display (ignored in this implementation) |

## Returns

**number**: Error code:
  - eOK (0): Success (always)

## Example

```lua
Help("triggers")

```

## See Also

[[DoCommand|Lua-API-0.0.0-dev-DoCommand]], [[GetInternalCommandsList|Lua-API-0.0.0-dev-GetInternalCommandsList]]

---

*Source: `world_commands.cpp` line 668*