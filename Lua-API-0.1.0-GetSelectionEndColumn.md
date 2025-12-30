# GetSelectionEndColumn

**Category:** [[Information Functions|Lua-API-0.1.0-Info]]

```lua
world.GetSelectionEndColumn()
```

Gets the column where the text selection ends in the output window.
Combined with line number, gives exact end position of selection.

## Returns

**number**: Column (1-based) where selection ends, 0 if no selection

## Example

```lua
local endCol = GetSelectionEndColumn()
local endLine = GetSelectionEndLine()
Note("Selection ends at line " .. endLine .. ", column " .. endCol)

```

## See Also

[[GetSelectionStartColumn|Lua-API-0.1.0-GetSelectionStartColumn]], [[GetSelectionStartLine|Lua-API-0.1.0-GetSelectionStartLine]], [[GetSelectionEndLine|Lua-API-0.1.0-GetSelectionEndLine]]

---

*Source: `world_info.cpp` line 660*