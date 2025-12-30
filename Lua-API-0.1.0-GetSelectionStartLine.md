# GetSelectionStartLine

**Category:** [[Information Functions|Lua-API-0.1.0-Info]]

```lua
world.GetSelectionStartLine()
```

Gets the line number where the text selection starts in the output window.
Use with GetSelectionEndLine to determine the selected range.

## Returns

**number**: Line number (1-based) where selection starts, 0 if no selection

## Example

```lua
local startLine = GetSelectionStartLine()
local endLine = GetSelectionEndLine()
if startLine > 0 then
    Note("Selected lines " .. startLine .. " to " .. endLine)
end

```

## See Also

[[GetSelectionEndLine|Lua-API-0.1.0-GetSelectionEndLine]], [[GetSelectionStartColumn|Lua-API-0.1.0-GetSelectionStartColumn]], [[GetSelectionEndColumn|Lua-API-0.1.0-GetSelectionEndColumn]]

---

*Source: `world_info.cpp` line 593*