# Base64Decode

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.Base64Decode(text)
```

Decodes a Base64-encoded string.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | Base64-encoded string |

## Returns

**string**: Decoded string (binary safe)

## Example

```lua
local original = Base64Decode(encoded)

```

## See Also

[[Base64Encode|Lua-API-0.3.0-Base64Encode]], [[utils.base64decode|Lua-API-0.3.0-utils-base64decode]]

---

*Source: `world_utilities.cpp` line 216*