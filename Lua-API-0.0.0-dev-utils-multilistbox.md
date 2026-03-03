# utils.multilistbox

**Category:** [[Utils Library|Lua-API-0.0.0-dev-Utils]]

```lua
utils.multilistbox(message, title, choices_table, [defaults_table])
```

Shows a multi-selection list dialog.


Example:
selected = utils.multilistbox("Select colors:", "Colors",
{red="Red Color", blue="Blue Color", green="Green Color"},
{red=true, blue=true})
if selected.red then ... end

---

*Source: `lua_utils.cpp` line 992*