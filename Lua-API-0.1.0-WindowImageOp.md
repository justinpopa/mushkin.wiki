# WindowImageOp

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowImageOp(name, action, left, top, right, bottom, penColor, penStyle, penWidth, brushColor, imageId, ellipseWidth, ellipseHeight)
```

Draws shapes using an image as a brush pattern for fills.

Action codes:
1 = Frame rectangle
2 = Fill rectangle with image pattern
3 = Rounded rectangle
4 = Ellipse frame
5 = Filled ellipse with image pattern

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `action` | number | Drawing operation (1-5) |
| `left` | number | Left coordinate |
| `top` | number | Top coordinate |
| `right` | number | Right coordinate |
| `bottom` | number | Bottom coordinate |
| `penColor` | number | Outline color (BGR) |
| `penStyle` | number | Pen style (0=solid, etc.) |
| `penWidth` | number | Pen width in pixels |
| `brushColor` | number | Background color (BGR) |
| `imageId` | string | Image ID for brush pattern |
| `ellipseWidth` | number | Corner width for rounded rect (optional) |
| `ellipseHeight` | number | Corner height for rounded rect (optional) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Create a pattern image then use it as brush
WindowCreateImage("mywin", "dots", 0xAA, 0x55, 0xAA, 0x55, 0xAA, 0x55, 0xAA, 0x55)
WindowImageOp("mywin", 2, 10, 10, 100, 100, 0, 0, 0, 0xFFFFFF, "dots")

```

## See Also

[[WindowCreateImage|Lua-API-0.1.0-WindowCreateImage]], [[WindowRectOp|Lua-API-0.1.0-WindowRectOp]], [[WindowCircleOp|Lua-API-0.1.0-WindowCircleOp]]

---

*Source: `world_miniwindows.cpp` line 2923*