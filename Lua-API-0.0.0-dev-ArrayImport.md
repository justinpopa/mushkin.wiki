# ArrayImport

**Category:** [[Array Functions|Lua-API-0.0.0-dev-Arrays]]

```lua
world.ArrayImport(...)
```

ArrayImport - Import key-value pairs from delimited string

Lua: result = ArrayImport(name, values, delimiter)

Format: key1<delim>value1<delim>key2<delim>value2...
Must have even number of values (key-value pairs).
Escaped delimiters (\<delim>) and double backslashes (\\) are unescaped.

eArrayDoesNotExist, eBadDelimiter, eArrayNotEvenNumberOfValues,
eCannotImport if appropriate errors

---

*Source: `world_arrays.cpp` line 549*