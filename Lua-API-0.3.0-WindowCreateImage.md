# WindowCreateImage

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowCreateImage(name, imageId, row1, row2, row3, row4, row5, row6, row7, row8)
```

Creates an 8x8 monochrome image from row bit patterns.
Each row is 8 bits where bit 7 is the leftmost pixel.
Useful for creating small icons or patterns programmatically.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `imageId` | string | Image identifier |
| `row1` | number | Bit pattern for row 1 (0-255) |
| `row2` | number | Bit pattern for row 2 |
| `row3` | number | Bit pattern for row 3 |
| `row4` | number | Bit pattern for row 4 |
| `row5` | number | Bit pattern for row 5 |
| `row6` | number | Bit pattern for row 6 |
| `row7` | number | Bit pattern for row 7 |
| `row8` | number | Bit pattern for row 8 |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Create a simple arrow pattern
WindowCreateImage("mywin", "arrow",
    0x18,  -- 00011000
    0x3C,  -- 00111100
    0x7E,  -- 01111110
    0xFF,  -- 11111111
    0x18,  -- 00011000
    0x18,  -- 00011000
    0x18,  -- 00011000
    0x18)  -- 00011000

```

## See Also

[[WindowLoadImage|Lua-API-0.3.0-WindowLoadImage]], [[WindowImageOp|Lua-API-0.3.0-WindowImageOp]]

---

*Source: `world_miniwindows.cpp` line 2859*