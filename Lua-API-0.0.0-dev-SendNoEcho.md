# SendNoEcho

**Category:** [[Network Functions|Lua-API-0.0.0-dev-Network]]

```lua
world.SendNoEcho(text)
```

Sends text to the MUD silently - no echo to output, no queueing, and no
logging. Useful for sending sensitive data like passwords.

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
-- Send password without echoing
SendNoEcho(password)

```

## See Also

[[Send|Lua-API-0.0.0-dev-Send]], [[SendImmediate|Lua-API-0.0.0-dev-SendImmediate]], [[SendSpecial|Lua-API-0.0.0-dev-SendSpecial]]

---

*Source: `world_network.cpp` line 170*