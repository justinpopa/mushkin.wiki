# SendImmediate

**Category:** [[Network Functions|Lua-API-0.0.0-dev-Network]]

```lua
world.SendImmediate(text)
```

Sends text to the MUD immediately, bypassing the command queue. Use this
when you need to send something urgently without waiting for queued commands.
Echoing and logging follow the world's display settings.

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
-- Send urgent command immediately
SendImmediate("flee")

```

## See Also

[[Send|Lua-API-0.0.0-dev-Send]], [[SendNoEcho|Lua-API-0.0.0-dev-SendNoEcho]], [[SendSpecial|Lua-API-0.0.0-dev-SendSpecial]]

---

*Source: `world_network.cpp` line 129*