# DeleteLines

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.DeleteLines(count)
```

Deletes the specified number of lines from the end of the output buffer.
If a sentinel (empty, no hard_return) line is present at the back it is
counted as one of the lines to delete so the visible line count decreases
by exactly `count`.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `count` | integer | Number of lines to delete (no-op if <= 0) |

## Example

```lua
DeleteLines(5)  -- remove the last 5 visible lines

```

## See Also

[[DeleteOutput|Lua-API-0.0.0-dev-DeleteOutput]]

---

*Source: `world_output.cpp` line 1621*