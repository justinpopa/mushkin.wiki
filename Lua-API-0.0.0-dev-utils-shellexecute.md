# utils.shellexecute

**Category:** [[Utils Library|Lua-API-0.0.0-dev-Utils]]

```lua
utils.shellexecute(filename, [params], [defdir], [operation])
```

Opens a file, URL, or executes a command using the system's default application.
Cross-platform implementation using Qt.


Examples:
utils.shellexecute("http://www.gammon.com.au/")  -- Open URL
utils.shellexecute("file.txt")                   -- Open with default editor
utils.shellexecute("mailto:someone@example.com") -- Open mail client

---

*Source: `lua_utils.cpp` line 1236*