# GetVariable

**Category:** [[Variable Functions|Lua-API-0.0.0-dev-Variables]]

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

[[SetVariable|Lua-API-0.0.0-dev-SetVariable]], [[DeleteVariable|Lua-API-0.0.0-dev-DeleteVariable]], [[GetVariableList|Lua-API-0.0.0-dev-GetVariableList]]

---

*Source: `world_variables.cpp` line 11*