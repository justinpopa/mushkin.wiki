# WindowDelete

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowDelete(name)
```

Deletes a miniwindow and frees all associated resources including
fonts, images, and hotspots. Cannot delete a window during its
own callback execution.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist
  - eItemInUse: Window is executing a script callback

## Example

```lua
-- Clean up a window when done
WindowDelete("mywin")

-- Delete all windows from a list
for _, name in ipairs(WindowList()) do
    WindowDelete(name)
end

```

## See Also

[[WindowCreate|Lua-API-0.3.0-WindowCreate]], [[WindowList|Lua-API-0.3.0-WindowList]], [[WindowShow|Lua-API-0.3.0-WindowShow]]

---

*Source: `world_miniwindows.cpp` line 298*