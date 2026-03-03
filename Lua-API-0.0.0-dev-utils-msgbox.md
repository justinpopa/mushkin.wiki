# utils.msgbox

**Category:** [[Utils Library|Lua-API-0.0.0-dev-Utils]]

```lua
utils.msgbox(message, title, type, icon, default)
```

Displays a message box dialog and returns the button clicked.

"ok", "abortretryignore", "okcancel", "retrycancel", "yesno", "yesnocancel"
"!" = warning, "?" = question, "i" = information, "." = no icon

"ok", "yes", "no", "cancel", "abort", "retry", "ignore", "other"

Based on lua_utils.cpp

---

*Source: `lua_utils.cpp` line 168*