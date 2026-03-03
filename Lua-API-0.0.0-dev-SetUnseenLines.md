# SetUnseenLines

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.SetUnseenLines(counter)
```

Overrides the "unseen lines" counter — the number of lines that have arrived
since the user last scrolled to the bottom of the output window.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `counter` | integer | New unseen-line count |

## Example

```lua
SetUnseenLines(0)  -- mark all output as seen
```

---

*Source: `world_output.cpp` line 1793*