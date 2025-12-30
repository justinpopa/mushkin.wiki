# GetFrame

**Category:** [[Information Functions|Lua-API-0.1.0-Info]]

```lua
world.GetFrame()
```

Gets the native window handle/ID for the main application window.
Can be used for platform-specific window operations or integration.

Returns the Qt window ID (winId), which on Windows corresponds to HWND,
on macOS to NSView*, and on Linux/X11 to Window (XID).

## Returns

**lightuserdata**: Native window handle

## Example

```lua
local hwnd = GetFrame()
-- Can be passed to external libraries that need window handle

```

## See Also

[[GetSystemMetrics|Lua-API-0.1.0-GetSystemMetrics]], [[GetDeviceCaps|Lua-API-0.1.0-GetDeviceCaps]]

---

*Source: `world_info.cpp` line 552*