# GetVariable

**Category:** [[Variable Functions|Lua-API-0.1.0-Variables]]

```lua
world.GetVariable(name)
```

Retrieves the value of a stored variable.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | The variable name to look up |

## Returns

**string**: The variable's value if it exists
**nil**: If the variable does not exist or has no value

## Example

```lua
local hp = GetVariable("current_hp")
if hp then
    print("HP: " .. hp)
else
    print("HP not set")
end

```

## See Also

[[SetVariable|Lua-API-0.1.0-SetVariable]], [[DeleteVariable|Lua-API-0.1.0-DeleteVariable]], [[GetVariableList|Lua-API-0.1.0-GetVariableList]]

---

*Source: `world_variables.cpp` line 11*