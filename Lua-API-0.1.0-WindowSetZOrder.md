# WindowSetZOrder

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowSetZOrder(name, zOrder)
```

Sets the z-order of a miniwindow for controlling draw order.
Lower z-order values draw first (underneath), higher values draw last (on top).
Windows with the same z-order are drawn in alphabetical order by name.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `zOrder` | number | Z-order value (lower = draw first) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Put this window on top
WindowSetZOrder("tooltip", 100)

-- Put this window behind others
WindowSetZOrder("background", -10)

```

## See Also

[[WindowCreate|Lua-API-0.1.0-WindowCreate]], [[WindowInfo|Lua-API-0.1.0-WindowInfo]], [[WindowPosition|Lua-API-0.1.0-WindowPosition]]

---

*Source: `world_miniwindows.cpp` line 251*