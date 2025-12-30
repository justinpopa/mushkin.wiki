# GetClipboard

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.GetClipboard()
```

Returns the current contents of the system clipboard as a string.
Only retrieves text content; other clipboard formats are ignored.

## Returns

**string**: Clipboard text, or empty string if no text available

## Example

```lua
-- Get clipboard contents
local text = GetClipboard()
if text ~= "" then
    Note("Clipboard: " .. text)
else
    Note("Clipboard is empty")
end

-- Execute clipboard contents as command
local cmd = GetClipboard()
if cmd ~= "" then
    Execute(cmd)
end

```

## See Also

[[SetClipboard|Lua-API-0.1.0-SetClipboard]]

---

*Source: `world_utilities.cpp` line 1764*