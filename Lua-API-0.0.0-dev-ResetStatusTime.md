# ResetStatusTime

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.ResetStatusTime()
```

Resets the status-bar timestamp to the current date/time. The status time
records when the mouse was last over a particular output line and is
displayed in the world's status bar.

## Example

```lua
ResetStatusTime()
```

---

*Source: `world_output.cpp` line 1813*