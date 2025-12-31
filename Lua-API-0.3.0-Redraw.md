# Redraw

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.Redraw()
```

Forces a redraw of all views and miniwindows.
Useful after making changes that need immediate visual update.

## Example

```lua
-- Update display after batch changes
WindowCreate("mywin", 0, 0, 200, 100, 1, 0, 0)
WindowRectOp("mywin", 2, 0, 0, 200, 100, 0xFF0000)
WindowText("mywin", "font", "Hello", 10, 10, 0, 0, 0xFFFFFF)
Redraw()  -- Force immediate display update

```

## See Also

[[Repaint|Lua-API-0.3.0-Repaint]]

---

*Source: `world_utilities.cpp` line 3500*