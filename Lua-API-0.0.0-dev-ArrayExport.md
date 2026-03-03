# ArrayExport

**Category:** [[Array Functions|Lua-API-0.0.0-dev-Arrays]]

```lua
world.ArrayExport(...)
```

ArrayExport - Export array as delimited string

Lua: result = ArrayExport(name, delimiter)

Format: key1<delim>value1<delim>key2<delim>value2...
Backslashes and delimiters in keys/values are escaped with backslash.

---

*Source: `world_arrays.cpp` line 435*