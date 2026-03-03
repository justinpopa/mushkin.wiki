# SetAliasOption

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.SetAliasOption(alias_name, option_name, value)
```

Sets an option value for an alias using named option strings.
Changes take effect immediately for subsequent alias matches.

Numeric options: send_to, sequence, user
Boolean options: enabled, expand_variables, ignore_case, omit_from_log,
omit_from_command_history, omit_from_output, menu, keep_evaluating,
echo_alias, temporary, one_shot
String options: group, match, script, send, variable

Note: The "regexp" option cannot be changed after creation.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `alias_name` | string | Name of the alias |
| `option_name` | string | Name of the option (case-insensitive) |
| `value` | varies | New value for the option |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eAliasNotFound: No alias with this name
  - eAliasCannotBeEmpty: Tried to set empty match pattern
  - eUnknownOption: Invalid option name
  - ePluginCannotSetOption: Option cannot be modified (regexp)

## Example

```lua
-- Change alias sequence for priority
SetAliasOption("heal", "sequence", 50)

```

```lua
-- Update the response text
SetAliasOption("heal", "send", "cast 'cure critical'")

```

## See Also

[[GetAliasOption|Lua-API-0.0.0-dev-GetAliasOption]], [[EnableAlias|Lua-API-0.0.0-dev-EnableAlias]], [[AddAlias|Lua-API-0.0.0-dev-AddAlias]]

---

*Source: `world_aliases.cpp` line 844*