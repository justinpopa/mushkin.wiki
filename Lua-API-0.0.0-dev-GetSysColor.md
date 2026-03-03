# GetSysColor

**Category:** [[Information Functions|Lua-API-0.0.0-dev-Info]]

```lua
world.GetSysColor(index)
```

Gets a system/theme color value by index. Maps Windows COLOR_* constants
to Qt palette colors for cross-platform compatibility.

Common indices:
- 0: Scrollbar
- 1: Desktop/background
- 5: Window background
- 8: Window text
- 13: Highlight/selection
- 14: Highlighted text
- 15: Button face
- 18: Button text

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `index` | number | Windows COLOR_* constant value |

## Returns

**number**: RGB color value (0xRRGGBB format)

## Example

```lua
local bgColor = GetSysColor(5)  -- Window background
local r = bit.band(bit.rshift(bgColor, 16), 0xFF)
local g = bit.band(bit.rshift(bgColor, 8), 0xFF)
local b = bit.band(bgColor, 0xFF)

```

## See Also

[[GetSystemMetrics|Lua-API-0.0.0-dev-GetSystemMetrics]], [[GetDeviceCaps|Lua-API-0.0.0-dev-GetDeviceCaps]], [[ColourNameToRGB|Lua-API-0.0.0-dev-ColourNameToRGB]]

---

*Source: `world_info.cpp` line 180*