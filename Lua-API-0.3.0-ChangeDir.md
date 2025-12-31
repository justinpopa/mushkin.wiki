# ChangeDir

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.ChangeDir(path)
```

Changes the current working directory for the application.
Affects relative paths in subsequent file operations.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `path` | string | Directory path to change to (absolute or relative) |

## Returns

**boolean**: true if successful, false if directory doesn't exist

## Example

```lua
-- Change to plugin directory
local success = ChangeDir(GetPluginInfo(GetPluginID(), 20))
if success then
    Note("Changed to plugin directory")
end

-- Use absolute path
ChangeDir("/Users/player/muds/data")

```

## See Also

[[GetInfo|Lua-API-0.3.0-GetInfo]]

---

*Source: `world_utilities.cpp` line 943*