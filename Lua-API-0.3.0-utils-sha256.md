# utils.sha256

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
utils.sha256(text)
```

Computes SHA-256 hash of text and returns it as a hex string.
SHA-256 is cryptographically secure and suitable for password hashing.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | String to hash (binary safe) |

## Returns

**string**: 64-character hex SHA-256 hash (lowercase)

## Example

```lua
local hash = utils.sha256("secret data")
Note("SHA-256: " .. hash)

```

## See Also

[[utils.md5|Lua-API-0.3.0-utils-md5]], [[Hash|Lua-API-0.3.0-Hash]]

---

*Source: `world_utilities.cpp` line 105*