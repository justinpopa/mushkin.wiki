# SendImmediate

**Category:** [[Network Functions|Lua-API-0.1.0-Network]]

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

[[Send|Lua-API-0.1.0-Send]], [[SendNoEcho|Lua-API-0.1.0-SendNoEcho]], [[SendSpecial|Lua-API-0.1.0-SendSpecial]]

---

*Source: `world_network.cpp` line 135*