# utils.md5

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
utils.md5(text)
```

Computes MD5 hash of text and returns it as a hex string.
Note: MD5 is not cryptographically secure; use SHA-256 for security.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | String to hash (binary safe) |

## Returns

**string**: 32-character hex MD5 hash (lowercase)

## Example

```lua
local hash = utils.md5("hello world")
Note("MD5: " .. hash)  -- "5eb63bbbe01eeed093cb22bb8f5acdc3"

```

## See Also

[[utils.sha256|Lua-API-0.3.0-utils-sha256]], [[Hash|Lua-API-0.3.0-Hash]]

---

*Source: `world_utilities.cpp` line 75*