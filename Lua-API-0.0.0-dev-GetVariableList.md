# GetVariableList

**Category:** [[Variable Functions|Lua-API-0.0.0-dev-Variables]]

```lua
world.GetVariableList()
```

Returns a list of all variable names in the current scope. Useful for
iterating over all stored variables or debugging.

## Returns

**table**: An array of variable names (strings), indexed 1 to n.
  Returns an empty table if no variables exist.

## Example

```lua
local vars = GetVariableList()
for i, name in ipairs(vars) do
    print(name .. " = " .. (GetVariable(name) or "nil"))
end

```

```lua
-- Check if any variables exist
if #GetVariableList() == 0 then
    print("No variables stored")
end

```

## See Also

[[GetVariable|Lua-API-0.0.0-dev-GetVariable]], [[SetVariable|Lua-API-0.0.0-dev-SetVariable]], [[DeleteVariable|Lua-API-0.0.0-dev-DeleteVariable]]

---

*Source: `world_variables.cpp` line 182*