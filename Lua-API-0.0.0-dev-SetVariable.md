# SetVariable

**Category:** [[Variable Functions|Lua-API-0.0.0-dev-Variables]]

```lua
world.SetVariable(name, value)
```

Stores a value in a named variable. Creates the variable if it doesn't exist,
or updates the existing value if it does.

Variable names must be valid identifiers (alphanumeric and underscore, not
starting with a digit). Leading/trailing whitespace is trimmed automatically.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | The variable name (must be a valid identifier) |
| `value` | string | The value to store |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eInvalidObjectLabel (30008): Invalid variable name

## Example

```lua
SetVariable("player_name", "Gandalf")
SetVariable("current_hp", "100")  -- Note: values are always strings

```

## See Also

[[GetVariable|Lua-API-0.0.0-dev-GetVariable]], [[DeleteVariable|Lua-API-0.0.0-dev-DeleteVariable]], [[GetVariableList|Lua-API-0.0.0-dev-GetVariableList]]

---

*Source: `world_variables.cpp` line 66*