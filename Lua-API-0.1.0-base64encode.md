# Base64Encode

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.Base64Encode(text)
```

Encodes text to Base64 format.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | String to encode (binary safe) |

## Returns

**string**: Base64-encoded string

## Example

```lua
local encoded = Base64Encode("binary\x00data")

```

## See Also

[[Base64Decode|Lua-API-0.1.0-Base64Decode]], [[utils.base64encode|Lua-API-0.1.0-utils-base64encode]]

---

*Source: `world_utilities.cpp` line 188*