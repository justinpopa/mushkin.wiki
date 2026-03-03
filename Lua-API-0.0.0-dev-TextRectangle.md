# TextRectangle

**Category:** [[Settings Functions|Lua-API-0.0.0-dev-Settings]]

```lua
world.TextRectangle(...)
```

TextRectangle - Configure the text rectangle for text display

Text Rectangle Architecture

Based on CMUSHclientDoc::TextRectangle() from methods_output.cpp

Sets up a bounded rectangle within the output window where text is displayed.
Miniwindows are positioned in the margins outside this rectangle.

Negative values for Right and Bottom are treated as offsets from the window edges:
- Right <= 0: means "Right = window_width + Right"
- Bottom <= 0: means "Bottom = window_height + Bottom"

Example: TextRectangle(7, 278, -10, -12, ...)
Left margin: 7 pixels
Top margin: 278 pixels
Right margin: 10 pixels from right edge
Bottom margin: 12 pixels from bottom edge

---

*Source: `world_settings.cpp` line 1940*