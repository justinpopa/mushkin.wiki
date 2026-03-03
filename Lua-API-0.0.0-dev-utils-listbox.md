# utils.listbox

**Category:** [[Utils Library|Lua-API-0.0.0-dev-Utils]]

```lua
utils.listbox(message, title, choices_table, default_key)
```

Shows a list selection dialog.


Example:
key = utils.listbox("Pick a direction:", "Directions",
{n="North", s="South", e="East", w="West"},
"n")

---

*Source: `lua_utils.cpp` line 699*