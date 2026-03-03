# utils.choose

**Category:** [[Utils Library|Lua-API-0.0.0-dev-Utils]]

```lua
utils.choose(message, title, choices_table, default_key)
```

Shows a combo box (dropdown) selection dialog.


Example:
key = utils.choose("Pick a color:", "Colors",
{red="Red Color", blue="Blue Color", green="Green Color"},
"blue")

---

*Source: `lua_utils.cpp` line 585*