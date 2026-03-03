# GetPluginInfo

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.GetPluginInfo(pluginID, infoType)
```

Retrieves metadata about a plugin. The return type varies based on the
info type requested.

Info types:
- 1: Name (string)
- 2: Author (string)
- 3: Description (string)
- 4: Script filename (string)
- 5: Script language (string)
- 6: Source file path (string)
- 7: Plugin ID/GUID (string)
- 8: Purpose (string)
- 9: Trigger count (number)
- 10: Alias count (number)
- 11: Timer count (number)
- 12: Variable count (number)
- 13: Date written (string, ISO format)
- 14: Date modified (string, ISO format)
- 15: Save state flag (boolean)
- 16: Scripting enabled (boolean)
- 17: Plugin enabled (boolean)
- 18: Required version (number)
- 19: Plugin version (number)
- 20: Plugin directory with trailing slash (string)
- 21: Load order (number)
- 22: Date installed (string, ISO format)
- 23: Calling plugin ID (string)
- 24: Script time taken in seconds (number)
- 25: Sequence number (number)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Plugin GUID to query |
| `infoType` | number | Type of information to retrieve (1-25) |

## Example

```lua
local id = GetPluginID()
local name = GetPluginInfo(id, 1)
local version = GetPluginInfo(id, 19)
Note(name .. " v" .. version)

```

```lua
-- Get plugin's directory for file operations
local dir = GetPluginInfo(GetPluginID(), 20)
local filepath = dir .. "data.txt"

```

## See Also

[[GetPluginList|Lua-API-0.0.0-dev-GetPluginList]], [[IsPluginInstalled|Lua-API-0.0.0-dev-IsPluginInstalled]], [[GetPluginID|Lua-API-0.0.0-dev-GetPluginID]]

---

*Source: `world_plugins.cpp` line 383*