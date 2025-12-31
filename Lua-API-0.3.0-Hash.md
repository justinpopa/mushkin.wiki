# Hash

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.Hash(text)
```

Computes SHA-256 hash of text and returns it as a hex string.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | String to hash (binary safe) |

## Returns

**string**: 64-character hex SHA-256 hash (lowercase)

## Example

```lua
local hash = Hash("password123")
Note("SHA-256: " .. hash)

```

## See Also

[[utils.md5|Lua-API-0.3.0-utils-md5]], [[utils.sha256|Lua-API-0.3.0-utils-sha256]]

---

*Source: `world_utilities.cpp` line 46*