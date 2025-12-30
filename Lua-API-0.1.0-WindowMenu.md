# WindowMenu

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowMenu(name, x, y, menuString)
```

Shows a popup context menu and returns the selected item number.
Blocks until user selects an item or cancels.

Menu prefix flags:
">" - Start submenu (text is submenu title)
"<" - End submenu, return to parent
"+" - Checked item (checkmark shown)
"!" - Default/bold item
"^" - Disabled/grayed item
"-" - Separator line
"~" - Column break (not implemented)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `x` | number | X coordinate (miniwindow-relative) |
| `y` | number | Y coordinate (miniwindow-relative) |
| `menuString` | string | Pipe-separated menu items with prefix flags |

## Returns

**string**: Selected item's 1-based position number, or "" if canceled

## Example

```lua
-- Simple menu
local result = WindowMenu("mywin", 10, 10, "Attack|Defend|Run")
if result == "1" then Note("Attack!") end

-- Menu with separator and disabled item
local result = WindowMenu("mywin", 10, 10, "New|Open|-|^Save|Save As")

-- Menu with submenu
local result = WindowMenu("mywin", 10, 10, "File|>Edit|Cut|Copy|Paste|<|Help")

```

## See Also

[[WindowAddHotspot|Lua-API-0.1.0-WindowAddHotspot]]

---

*Source: `world_miniwindows.cpp` line 2343*