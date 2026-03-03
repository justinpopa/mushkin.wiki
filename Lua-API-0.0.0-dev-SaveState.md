# SaveState

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.SaveState()
```

Saves the current plugin's variables and state to its state file. The state
file is automatically loaded when the plugin is next loaded, allowing
persistent storage of plugin data.

Must be called from within a plugin context.

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNotAPlugin (30036): Not called from a plugin
  - ePluginCouldNotSaveState (30037): Save failed (disk error, etc.)

## Example

```lua
-- Save important data before disconnecting
SetVariable("last_room", current_room)
SetVariable("gold", tostring(gold_count))
SaveState()

```

## See Also

[[GetVariable|Lua-API-0.0.0-dev-GetVariable]], [[SetVariable|Lua-API-0.0.0-dev-SetVariable]]

---

*Source: `world_plugins.cpp` line 955*