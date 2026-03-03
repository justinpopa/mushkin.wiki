# Hyperlink

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.Hyperlink(action, text, hint, forecolour, backcolour, url)
```

Displays a clickable hyperlink in the output window. When clicked, the action
is either sent to the MUD as a command or opened in the system browser.

false)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `action` | string | Command to send when clicked, or URL if url=true (required) |
| `text` | string | Display text shown to user (optional, defaults to action) |
| `hint` | string | Tooltip text on hover (optional, defaults to action) |
| `forecolour` | string|number | Text color (optional, defaults to hyperlink color) |
| `backcolour` | string|number | Background color (optional, defaults to note background) |
| `url` | boolean | If true, opens in browser instead of sending to MUD (optional, defaults to |

## Example

```lua
-- Send command to MUD when clicked
Hyperlink("look north", "[North]", "Look to the north")

```

```lua
-- Open URL in browser
Hyperlink("https://example.com", "Visit Site", "Open in browser", "", "", true)

```

## See Also

[[ColourNote|Lua-API-0.0.0-dev-ColourNote]], [[Tell|Lua-API-0.0.0-dev-Tell]]

---

*Source: `world_output.cpp` line 304*