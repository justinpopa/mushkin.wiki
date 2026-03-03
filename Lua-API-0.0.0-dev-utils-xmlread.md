# utils.xmlread

**Category:** [[Utils Library|Lua-API-0.0.0-dev-Utils]]

```lua
utils.xmlread(xml_string)
```

Parses XML string into a Lua table structure.


Table structure:
{
name = "element_name",
attributes = { attr1 = "value1", ... },
nodes = { child_table1, child_table2, ... },
content = "text content",
empty = true  -- if self-closing tag
}

---

*Source: `lua_utils.cpp` line 1385*