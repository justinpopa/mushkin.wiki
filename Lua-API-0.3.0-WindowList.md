# WindowList

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowList()
```

Returns a table of all miniwindow names in this world.

## Returns

**table**: Array of window name strings (1-indexed)

## Example

```lua
-- List all windows
local windows = WindowList()
for i, name in ipairs(windows) do
    local visible = WindowInfo(name, 5)
    Note(name .. (visible and " (visible)" or " (hidden)"))
end

-- Count windows
Note("Total windows: " .. #WindowList())

```

## See Also

[[WindowCreate|Lua-API-0.3.0-WindowCreate]], [[WindowDelete|Lua-API-0.3.0-WindowDelete]], [[WindowInfo|Lua-API-0.3.0-WindowInfo]]

---

*Source: `world_miniwindows.cpp` line 2780*