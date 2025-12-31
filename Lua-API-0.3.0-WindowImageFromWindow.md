# WindowImageFromWindow

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowImageFromWindow(name, imageId, srcWindowName)
```

Copies the contents of another miniwindow as an image.
Useful for double-buffering or creating window snapshots.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Destination miniwindow name |
| `imageId` | string | Image identifier to store under |
| `srcWindowName` | string | Source miniwindow name to copy from |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Destination window doesn't exist

## Example

```lua
-- Create a snapshot of another window
WindowImageFromWindow("mywin", "snapshot", "otherwin")
WindowDrawImage("mywin", "snapshot", 0, 0, 0, 0, 1)

```

## See Also

[[WindowLoadImage|Lua-API-0.3.0-WindowLoadImage]], [[WindowDrawImage|Lua-API-0.3.0-WindowDrawImage]]

---

*Source: `world_miniwindows.cpp` line 1572*