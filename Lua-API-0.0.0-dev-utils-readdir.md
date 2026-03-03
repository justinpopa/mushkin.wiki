# utils.readdir

**Category:** [[Utils Library|Lua-API-0.0.0-dev-Utils]]

```lua
utils.readdir(pattern)
```

Returns a table of files matching the wildcard pattern.

Can use * and ? wildcards

Returns nil if no matches found

Example: t = utils.readdir("/backup/db_Automatic*")
for filename, _ in pairs(t) do
print(filename)
end

---

*Source: `lua_utils.cpp` line 267*