# GetHostName

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.GetHostName(ipAddress)
```

Looks up hostname for a given IP address (reverse DNS lookup).
Returns the hostname string or empty string if not found.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `ipAddress` | string | IPv4 address to look up (e.g., "8.8.8.8") |

## Returns

**string**: Hostname, or empty string if not found

## Example

```lua
local name = GetHostName("8.8.8.8")
if name ~= "" then
    Note("Hostname: " .. name)  -- e.g., "dns.google"
else
    Note("No reverse DNS entry")
end

```

## See Also

[[GetHostAddress|Lua-API-0.1.0-GetHostAddress]]

---

*Source: `world_utilities.cpp` line 3379*