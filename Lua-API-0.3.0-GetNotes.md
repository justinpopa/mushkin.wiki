# GetNotes

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.GetNotes()
```

Returns the world's notes/comments text.
These are the free-form notes stored with the world file.

## Returns

**string**: World notes text

## Example

```lua
local notes = GetNotes()
if notes ~= "" then
    Note("World notes:\n" .. notes)
end

```

## See Also

[[SetNotes|Lua-API-0.3.0-SetNotes]]

---

*Source: `world_utilities.cpp` line 3117*