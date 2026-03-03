# SendPush

**Category:** [[Network Functions|Lua-API-0.0.0-dev-Network]]

```lua
world.SendPush(text)
```

Sends text to the MUD and adds it to the command history for later recall.
The command can be retrieved with up-arrow. Uses world's echo setting,
bypasses queue, and doesn't log.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | Text to send to the MUD |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eWorldClosed (30002): Not connected to MUD
  - eItemInUse (30063): Plugin is processing sent text

## Example

```lua
-- Send and remember for history
SendPush("cast 'fireball' dragon")

```

## See Also

[[Send|Lua-API-0.0.0-dev-Send]], [[SendSpecial|Lua-API-0.0.0-dev-SendSpecial]]

---

*Source: `world_network.cpp` line 210*