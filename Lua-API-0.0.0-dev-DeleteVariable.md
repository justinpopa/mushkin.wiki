# DeleteVariable

**Category:** [[Variable Functions|Lua-API-0.0.0-dev-Variables]]

```lua
world.DeleteVariable(name)
```

Removes a variable from storage. The variable will no longer exist after
this call, and GetVariable will return nil for it.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | The variable name to delete |

## Returns

**number**: Error code:
  - eOK (0): Successfully deleted
  - eInvalidObjectLabel (30008): Invalid variable name
  - eVariableNotFound (30019): Variable does not exist

## Example

```lua
local result = DeleteVariable("temp_data")
if result == 0 then
    print("Variable deleted")
elseif result == 30019 then
    print("Variable didn't exist")
end

```

## See Also

[[GetVariable|Lua-API-0.0.0-dev-GetVariable]], [[SetVariable|Lua-API-0.0.0-dev-SetVariable]], [[GetVariableList|Lua-API-0.0.0-dev-GetVariableList]]

---

*Source: `world_variables.cpp` line 126*