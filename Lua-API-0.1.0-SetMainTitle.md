# SetMainTitle

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.SetMainTitle(...)
```

Sets the main application window title.
All arguments are concatenated to form the title.

## Example

```lua
-- Custom application title
SetMainTitle("Mushkin - ", character_name, " @ ", server_name)

```

## See Also

[[SetTitle|Lua-API-0.1.0-SetTitle]]

---

*Source: `world_utilities.cpp` line 3579*