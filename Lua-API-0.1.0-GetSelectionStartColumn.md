# GetSelectionStartColumn

**Category:** [[Information Functions|Lua-API-0.1.0-Info]]

```lua
world.GetSelectionStartColumn()
```

Gets the column where the text selection starts in the output window.
Combined with line number, gives exact start position of selection.

## Returns

**number**: Column (1-based) where selection starts, 0 if no selection

## Example

```lua
local startCol = GetSelectionStartColumn()
local startLine = GetSelectionStartLine()
Note("Selection starts at line " .. startLine .. ", column " .. startCol)

```

## See Also

[[GetSelectionEndColumn|Lua-API-0.1.0-GetSelectionEndColumn]], [[GetSelectionStartLine|Lua-API-0.1.0-GetSelectionStartLine]], [[GetSelectionEndLine|Lua-API-0.1.0-GetSelectionEndLine]]

---

*Source: `world_info.cpp` line 638*