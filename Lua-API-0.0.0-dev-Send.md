# Send

**Category:** [[Network Functions|Lua-API-0.0.0-dev-Network]]

```lua
world.Send(text)
```

Sends text to the MUD as if typed by the user. The text is processed through
aliases and added to the command queue for paced sending.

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
Send("look")
Send("say Hello, world!")

```

## See Also

[[SendImmediate|Lua-API-0.0.0-dev-SendImmediate]], [[SendNoEcho|Lua-API-0.0.0-dev-SendNoEcho]], [[SendSpecial|Lua-API-0.0.0-dev-SendSpecial]]

---

*Source: `world_network.cpp` line 9*