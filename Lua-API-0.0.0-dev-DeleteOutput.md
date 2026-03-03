# DeleteOutput

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.DeleteOutput()
```

Clears the entire output buffer, resetting the display to a blank state.
Resets the line counter, clears recent-lines history, and clears the
current text selection.

## Example

```lua
DeleteOutput()  -- wipe the output window

```

## See Also

[[DeleteLines|Lua-API-0.0.0-dev-DeleteLines]]

---

*Source: `world_output.cpp` line 1684*