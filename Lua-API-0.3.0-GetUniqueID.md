# GetUniqueID

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.GetUniqueID()
```

Returns a 24-character unique hex ID suitable for plugin IDs.
Based on UUID hashed with SHA-1, matching original MUSHclient.

## Returns

**string**: 24-character lowercase hex ID

## Example

```lua
local pluginId = GetUniqueID()
Note("Plugin ID: " .. pluginId)  -- e.g., "3e7dedcf168620e8f3e7d3a6"

```

## See Also

[[CreateGUID|Lua-API-0.3.0-CreateGUID]], [[GetUniqueNumber|Lua-API-0.3.0-GetUniqueNumber]]

---

*Source: `world_utilities.cpp` line 288*