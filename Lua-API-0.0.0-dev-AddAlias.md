# AddAlias

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.AddAlias(name, match, response, flags, script)
```

Creates a new alias that matches user input and performs an action.
Aliases can send text, execute scripts, or queue commands.

Flag values (combine with bitwise OR):
- eEnabled (1): Alias is active
- eKeepEvaluating (8): Continue checking other aliases after match
- eIgnoreAliasCase (32): Case-insensitive matching
- eOmitFromLogFile (64): Don't log alias matches
- eAliasRegularExpression (128): Use regex pattern
- eExpandVariables (512): Expand @variables in response
- eReplace (1024): Replace existing alias with same name
- eAliasSpeedWalk (2048): Treat response as speedwalk
- eAliasQueue (4096): Queue response instead of sending
- eAliasMenu (8192): Show in alias menu
- eTemporary (16384): Delete when world closes
- eAliasOmitFromOutput (65536): Don't show matched command
- eAliasOneShot (32768): Delete after first match

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Unique alias identifier |
| `match` | string | Pattern to match against user input |
| `response` | string | Text to send or script to execute |
| `flags` | number | Bitwise OR of flag constants |
| `script` | string | Script function name (optional) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eAliasAlreadyExists: Alias with this name exists (and eReplace not set)
  - eAliasCannotBeEmpty: Match pattern is empty
  - eInvalidObjectLabel: Invalid alias name

## Example

```lua
-- Simple alias to send a command
AddAlias("heal", "^heal$", "cast 'cure light'", eEnabled, "")

```

```lua
-- Regex alias with script callback
AddAlias("target", "^t (.+)$", "", eEnabled + eAliasRegularExpression, "OnTarget")

```

## See Also

[[DeleteAlias|Lua-API-0.0.0-dev-DeleteAlias]], [[EnableAlias|Lua-API-0.0.0-dev-EnableAlias]], [[GetAlias|Lua-API-0.0.0-dev-GetAlias]], [[IsAlias|Lua-API-0.0.0-dev-IsAlias]]

---

*Source: `world_aliases.cpp` line 175*