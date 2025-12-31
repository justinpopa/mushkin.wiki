# GetSelectionEndLine

**Category:** [[Information Functions|Lua-API-0.3.0-Info]]

```lua
world.GetSelectionEndLine()
```

Gets the line number where the text selection ends in the output window.
Use with GetSelectionStartLine to determine the selected range.

## Returns

**number**: Line number (1-based) where selection ends, 0 if no selection

## Example

```lua
local numLines = GetSelectionEndLine() - GetSelectionStartLine() + 1
Note("Selected " .. numLines .. " lines")

```

## See Also

[[GetSelectionStartLine|Lua-API-0.3.0-GetSelectionStartLine]], [[GetSelectionStartColumn|Lua-API-0.3.0-GetSelectionStartColumn]], [[GetSelectionEndColumn|Lua-API-0.3.0-GetSelectionEndColumn]]

---

*Source: `world_info.cpp` line 617*