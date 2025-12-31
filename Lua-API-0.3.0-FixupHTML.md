# FixupHTML

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.FixupHTML(string_to_convert)
```

HTML entity encoding - converts special characters to HTML entities
to prevent XSS vulnerabilities and ensure proper display.

Conversions:
- < → &lt;
- > → &gt;
- & → &amp;
- " → &quot;

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `string_to_convert` | string | Text to encode |

## Returns

**string**: HTML-safe encoded text

## Example

```lua
-- Escape user input for HTML display
local userInput = "<script>alert('xss')</script>"
local safe = FixupHTML(userInput)
Note(safe)  -- Output: &lt;script&gt;alert('xss')&lt;/script&gt;

-- Use in MXP/HTML output
local name = "Player<1>"
Tell(FixupHTML(name) .. " says hello")

```

## See Also

[[StripANSI|Lua-API-0.3.0-StripANSI]], [[FixupEscapeSequences|Lua-API-0.3.0-FixupEscapeSequences]]

---

*Source: `world_utilities.cpp` line 1481*