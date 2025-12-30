# utils.base64decode

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
utils.base64decode(text)
```

Decodes a Base64-encoded string back to its original form.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | Base64-encoded string |

## Returns

**string**: Decoded string (binary safe)

## Example

```lua
local decoded = utils.base64decode("SGVsbG8sIFdvcmxkIQ==")
Note(decoded)  -- "Hello, World!"

```

## See Also

[[utils.base64encode|Lua-API-0.1.0-utils-base64encode]], [[Base64Decode|Lua-API-0.1.0-Base64Decode]]

---

*Source: `world_utilities.cpp` line 161*