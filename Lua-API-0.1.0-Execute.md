# Execute

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.Execute(command)
```

Executes a command as if typed by the user. The command is processed
through the normal command pipeline including alias expansion and
command stacking (semicolon separation).

Before execution, calls ON_PLUGIN_COMMAND callback for all plugins.
If any plugin returns false, the command is not sent.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `command` | string | Command to execute |

## Returns

**number**: Error code:
  - eOK (0): Success

## Example

```lua
-- Execute a simple command
Execute("look")

-- Execute multiple commands (if command stacking enabled)
Execute("north;look;inventory")

-- Trigger an alias
Execute("heal self")  -- Will match alias patterns

```

## See Also

[[Send|Lua-API-0.1.0-Send]], [[SendNoEcho|Lua-API-0.1.0-SendNoEcho]], `DoCommand`

---

*Source: `world_utilities.cpp` line 333*