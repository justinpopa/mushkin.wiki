# WindowTransformImage

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowTransformImage(name, imageId, left, top, mode, mxx, mxy, myx, myy)
```

Applies an affine transformation to an image (rotate, scale, skew).
Uses a 2x2 transformation matrix.

Common transformations:
Rotation by θ: mxx=cos(θ), mxy=sin(θ), myx=-sin(θ), myy=cos(θ)
Scale by s: mxx=s, mxy=0, myx=0, myy=s
Horizontal flip: mxx=-1, mxy=0, myx=0, myy=1

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `imageId` | string | Image identifier |
| `left` | number | X translation offset (destination position) |
| `top` | number | Y translation offset (destination position) |
| `mode` | number | Draw mode (1 = opaque, 3 = transparent) |
| `mxx` | number | Matrix element [0][0] |
| `mxy` | number | Matrix element [0][1] |
| `myx` | number | Matrix element [1][0] |
| `myy` | number | Matrix element [1][1] |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Rotate image 45 degrees
local angle = math.rad(45)
local cos, sin = math.cos(angle), math.sin(angle)
WindowTransformImage("mywin", "img", 100, 100, 1, cos, sin, -sin, cos)

-- Scale image to 50%
WindowTransformImage("mywin", "img", 0, 0, 1, 0.5, 0, 0, 0.5)

```

## See Also

[[WindowDrawImage|Lua-API-0.3.0-WindowDrawImage]], [[WindowBlendImage|Lua-API-0.3.0-WindowBlendImage]]

---

*Source: `world_miniwindows.cpp` line 1916*