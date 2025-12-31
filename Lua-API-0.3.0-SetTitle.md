# SetTitle

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.SetTitle(...)
```

Sets the world window/tab title.
All arguments are concatenated to form the title.

## Example

```lua
-- Simple title
SetTitle("My MUD - ", character_name)

-- Show status in title
SetTitle(world_name, " - HP: ", hp, "/", maxhp)

```

## See Also

[[SetMainTitle|Lua-API-0.3.0-SetMainTitle]]

---

*Source: `world_utilities.cpp` line 3554*