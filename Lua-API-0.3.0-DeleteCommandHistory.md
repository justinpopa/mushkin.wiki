# DeleteCommandHistory

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.DeleteCommandHistory()
```

Clears all command history.
The up/down arrow recall will be empty after this.

## Example

```lua
-- Clear history for privacy
DeleteCommandHistory()
Note("Command history cleared")

```

## See Also

[[GetCommandList|Lua-API-0.3.0-GetCommandList]]

---

*Source: `world_utilities.cpp` line 3169*