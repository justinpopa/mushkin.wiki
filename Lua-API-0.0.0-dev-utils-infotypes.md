# utils.infotypes

**Category:** [[Utils Library|Lua-API-0.0.0-dev-Utils]]

```lua
utils.infotypes()
```

Returns a table mapping GetInfo type numbers to their descriptions.
Use with GetInfo() to understand what each info type returns.

## Example

```lua
for k, v in pairs(utils.infotypes()) do
    print(k, v, GetInfo(k))
end

```

## See Also

[[GetInfo|Lua-API-0.0.0-dev-GetInfo]]

---

*Source: `lua_utils.cpp` line 1780*