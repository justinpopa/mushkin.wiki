# DoCommand

**Category:** [[Command Functions|Lua-API-0.0.0-dev-Commands]]

```lua
world.DoCommand(command_name)
```

Executes a named internal world command. This provides Lua scripts with
access to built-in world actions that do not have dedicated Lua functions.
Command names are case-sensitive and match the original MUSHclient API.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `command_name` | string | Name of the command to execute |

## Returns

**number**: Error code:
  - eOK (0): Command executed successfully
  - eWorldOpen (30001): Connect attempted but world is already connected
  - eWorldClosed (30002): Disconnect attempted but world is not connected
  - eCouldNotOpenFile (30013): Save failed (no path or write error)
  - eNoSuchCommand (30054): Unknown command name

## Example

```lua
-- Save the world file from a trigger
DoCommand("Save")

```

```lua
-- Freeze output when combat starts
function OnCombatStart()
    DoCommand("FreezeOutput")
end

```

## See Also

[[GetInternalCommandsList|Lua-API-0.0.0-dev-GetInternalCommandsList]]

---

*Source: `world_commands.cpp` line 576*