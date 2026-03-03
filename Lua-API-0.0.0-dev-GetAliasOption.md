# GetAliasOption

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.GetAliasOption(alias_name, option_name)
```

Gets an option value for an alias using named option strings.
More readable alternative to GetAliasInfo's numeric codes.

Numeric options: send_to, sequence, user
Boolean options: enabled, expand_variables, ignore_case, omit_from_log,
omit_from_command_history, omit_from_output, regexp, menu,
keep_evaluating, echo_alias, temporary, one_shot
String options: group, match, script, send, variable

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `alias_name` | string | Name of the alias |
| `option_name` | string | Name of the option (case-insensitive) |

## Returns

**varies**: Option value, or nil if alias/option not found

## Example

```lua
-- Get the sequence number of an alias
local seq = GetAliasOption("heal", "sequence")

```

```lua
-- Check if alias uses regexp
if GetAliasOption("target", "regexp") then
    Note("Target uses regular expressions")
end

```

## See Also

[[SetAliasOption|Lua-API-0.0.0-dev-SetAliasOption]], [[GetAliasInfo|Lua-API-0.0.0-dev-GetAliasInfo]], [[GetAlias|Lua-API-0.0.0-dev-GetAlias]]

---

*Source: `world_aliases.cpp` line 752*