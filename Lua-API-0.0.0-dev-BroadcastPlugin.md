# BroadcastPlugin

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.BroadcastPlugin(message, text)
```

Sends a message to all enabled plugins (publish/subscribe pattern). Each
plugin's OnPluginBroadcast callback is called with the message code, sender
information, and text.

The sender plugin does not receive its own broadcast.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `message` | number | Numeric message code (user-defined) |
| `text` | string | Additional text data (optional, defaults to empty) |

## Returns

**number**: Count of plugins that received the message

## Example

```lua
-- Notify all plugins that combat started
local COMBAT_START = 1001
BroadcastPlugin(COMBAT_START, target_name)

```

```lua
-- In receiving plugin's OnPluginBroadcast:
function OnPluginBroadcast(msg, id, name, text)
    if msg == 1001 then
        Note("Combat started by " .. name .. " against " .. text)
    end
end

```

## See Also

[[CallPlugin|Lua-API-0.0.0-dev-CallPlugin]], [[GetPluginList|Lua-API-0.0.0-dev-GetPluginList]]

---

*Source: `world_plugins.cpp` line 839*