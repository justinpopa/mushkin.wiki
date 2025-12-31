# WindowWrite

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowWrite(name, filename)
```

Saves the miniwindow contents to an image file.
Supports BMP and PNG formats based on file extension.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `filename` | string | Output file path (must end in .bmp or .png) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Save window as PNG
WindowWrite("mywin", "screenshot.png")

-- Save with timestamp
local filename = "capture_" .. os.date("%Y%m%d_%H%M%S") .. ".png"
WindowWrite("mywin", filename)

```

## See Also

[[WindowCreate|Lua-API-0.3.0-WindowCreate]], [[WindowLoadImage|Lua-API-0.3.0-WindowLoadImage]]

---

*Source: `world_miniwindows.cpp` line 1705*