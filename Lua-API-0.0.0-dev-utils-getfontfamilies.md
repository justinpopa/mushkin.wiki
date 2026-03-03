# utils.getfontfamilies

**Category:** [[Utils Library|Lua-API-0.0.0-dev-Utils]]

```lua
utils.getfontfamilies()
```

Returns a table of available font families (font names).
Keys are font names, values are true.

Example: fonts = utils.getfontfamilies()
if fonts["Arial"] then ... end

Based on lua_utils.cpp

---

*Source: `lua_utils.cpp` line 54*