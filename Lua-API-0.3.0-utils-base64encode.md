# utils.base64encode

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
utils.base64encode(text)
```

Encodes text to Base64 format. Useful for transmitting binary
data as text or for basic obfuscation.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | String to encode (binary safe) |

## Returns

**string**: Base64-encoded string

## Example

```lua
local encoded = utils.base64encode("Hello, World!")
Note(encoded)  -- "SGVsbG8sIFdvcmxkIQ=="

```

## See Also

[[utils.base64decode|Lua-API-0.3.0-utils-base64decode]], [[Base64Encode|Lua-API-0.3.0-Base64Encode]]

---

*Source: `world_utilities.cpp` line 135*