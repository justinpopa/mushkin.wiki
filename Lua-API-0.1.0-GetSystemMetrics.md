# GetSystemMetrics

**Category:** [[Information Functions|Lua-API-0.1.0-Info]]

```lua
world.GetSystemMetrics(index)
```

Gets a system metric value by index. Maps Windows SM_* constants
to Qt screen/widget metrics for cross-platform compatibility.

Common indices:
- 0: SM_CXSCREEN - Screen width in pixels
- 1: SM_CYSCREEN - Screen height in pixels
- 2: SM_CXVSCROLL - Vertical scrollbar width
- 3: SM_CYHSCROLL - Horizontal scrollbar height
- 4: SM_CYCAPTION - Title bar height

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `index` | number | Windows SM_* constant value |

## Returns

**number**: Metric value in pixels

## Example

```lua
local screenWidth = GetSystemMetrics(0)
local screenHeight = GetSystemMetrics(1)
Note("Screen: " .. screenWidth .. "x" .. screenHeight)

```

## See Also

[[GetDeviceCaps|Lua-API-0.1.0-GetDeviceCaps]], [[GetSysColor|Lua-API-0.1.0-GetSysColor]]

---

*Source: `world_info.cpp` line 315*