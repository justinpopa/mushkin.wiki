# SetSelection

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.SetSelection(startLine, endLine, startCol, endCol)
```

Sets the current text selection in the output window. All parameters are
1-based and are converted to 0-based indices internally.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `startLine` | integer | First line of the selection (1-based) |
| `endLine` | integer | Last line of the selection (1-based) |
| `startCol` | integer | Start column within startLine (1-based) |
| `endCol` | integer | End column within endLine (1-based) |

## Example

```lua
SetSelection(1, 3, 1, 10)  -- select from line 1 col 1 to line 3 col 10

```

## See Also

`GetSelectionStartLine`, `GetSelectionEndLine`

---

*Source: `world_output.cpp` line 1718*