# GetDeviceCaps

**Category:** [[Information Functions|Lua-API-0.0.0-dev-Info]]

```lua
world.GetDeviceCaps(index)
```

Gets display device capabilities by index. Maps Windows device capability
constants to Qt screen metrics for cross-platform compatibility.

Common indices:
- 8: HORZRES - Horizontal resolution (pixels)
- 10: VERTRES - Vertical resolution (pixels)
- 12: BITSPIXEL - Color depth (bits per pixel)
- 88: LOGPIXELSX - Horizontal DPI
- 90: LOGPIXELSY - Vertical DPI
- 116: VREFRESH - Vertical refresh rate (Hz)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `index` | number | Windows device capability constant |

## Returns

**number**: Capability value

## Example

```lua
local dpi = GetDeviceCaps(88)
Note("Display DPI: " .. dpi)

```

## See Also

[[GetSystemMetrics|Lua-API-0.0.0-dev-GetSystemMetrics]], [[GetSysColor|Lua-API-0.0.0-dev-GetSysColor]]

---

*Source: `world_info.cpp` line 360*