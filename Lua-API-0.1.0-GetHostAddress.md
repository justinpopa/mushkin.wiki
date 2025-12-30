# GetHostAddress

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.GetHostAddress(hostname)
```

Looks up IP addresses for a given hostname (DNS resolution).
Returns IPv4 addresses only to match original MUSHclient behavior.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `hostname` | string | Hostname to look up (e.g., "example.com") |

## Returns

**table**: Array of IP address strings (1-indexed), empty if not found

## Example

```lua
local addrs = GetHostAddress("google.com")
for i, ip in ipairs(addrs) do
    Note("IP " .. i .. ": " .. ip)
end

-- Check if hostname resolves
local ips = GetHostAddress("myserver.com")
if #ips == 0 then
    Note("Could not resolve hostname")
end

```

## See Also

[[GetHostName|Lua-API-0.1.0-GetHostName]]

---

*Source: `world_utilities.cpp` line 3329*