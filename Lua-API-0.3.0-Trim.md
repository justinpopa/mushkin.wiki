# Trim

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.Trim(text)
```

Removes leading and trailing whitespace from text.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | String to trim |

## Returns

**string**: Trimmed string

## Example

```lua
local clean = Trim("  hello world  ")
Note("[" .. clean .. "]")  -- "[hello world]"
```

---

*Source: `world_utilities.cpp` line 242*