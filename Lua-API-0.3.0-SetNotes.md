# SetNotes

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.SetNotes(notes)
```

Sets the world's notes/comments text.
Marks the document as modified (will prompt to save on exit).

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `notes` | string | New notes text |

## Example

```lua
SetNotes("This world is for testing combat scripts")

-- Append to existing notes
local current = GetNotes()
SetNotes(current .. "\n" .. os.date() .. ": Session started")

```

## See Also

[[GetNotes|Lua-API-0.3.0-GetNotes]]

---

*Source: `world_utilities.cpp` line 3141*