# Save

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.Save(name)
```

Saves the current world to disk.
Triggers ON_PLUGIN_WORLD_SAVE callback for all plugins.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string, optional | File path to save to. If empty or nil, uses current world path. If world is new/unsaved, shows Save As dialog. |

## Returns

**boolean**: true on success, false on failure or cancel

## Example

```lua
-- Save to current file
if Save() then
    Note("World saved successfully")
end

-- Save to specific file
Save("/path/to/backup.mcl")

-- Auto-save on disconnect
function OnDisconnect()
    Save()
end

```

## See Also

[[SetChanged|Lua-API-0.1.0-SetChanged]]

---

*Source: `world_utilities.cpp` line 4629*