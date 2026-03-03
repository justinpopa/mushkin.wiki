# utils.setbackgroundcolour

**Category:** [[Utils Library|Lua-API-0.0.0-dev-Utils]]

```lua
utils.setbackgroundcolour(colour) -> nil Based on lua_utils.cpp:setbackgroundcolour (original MUSHclient)
```

Sets the background color of the main frame/window.
This is different from SetBackgroundColour which sets the world window background.


NOTE: Not yet implemented in Qt port. Main frame background color setting
is not currently supported. This function exists for compatibility but does nothing.

---

*Source: `lua_utils.cpp` line 2411*