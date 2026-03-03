# InfoFont

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.InfoFont(fontName, size, style)
```

Sets the info bar font family, size, and style. Any parameter can be
omitted or set to a default value to keep the current setting.

Style values (can be combined):
- 0: Normal
- 1: Bold
- 2: Italic
- 4: Underline
- 8: Strikeout

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `fontName` | string | Font family name (optional, empty string keeps current) |
| `size` | number | Font size in points (optional, 0 or negative keeps current) |
| `style` | number | Style flags (optional, 0-15, bitwise OR of style values) |

## Example

```lua
-- Large bold monospace font
InfoFont("Consolas", 14, 1)
Info("IMPORTANT STATUS")

```

```lua
-- Just change the size, keep font and style
InfoFont("", 12, 0)

```

## See Also

[[Info|Lua-API-0.0.0-dev-Info]], [[InfoClear|Lua-API-0.0.0-dev-InfoClear]], [[InfoColour|Lua-API-0.0.0-dev-InfoColour]]

---

*Source: `world_output.cpp` line 1403*