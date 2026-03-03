# Bookmark

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.Bookmark(lineNumber [, set])
```

Sets or clears the bookmark flag on the specified output line.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `lineNumber` | integer | 1-based line number |
| `set` | boolean, optional | true to set bookmark, false to clear (default: true) |

## Example

```lua
Bookmark(10)         -- bookmark line 10
Bookmark(10, false)  -- remove bookmark from line 10
```

---

*Source: `world_output.cpp` line 1757*