# SendSpecial

**Category:** [[Network Functions|Lua-API-0.0.0-dev-Network]]

```lua
world.SendSpecial(text, echo, queue, log, history)
```

Sends text to the MUD with full control over all send options. This is the
most flexible send function, allowing precise control over echoing, queueing,
logging, and command history.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | Text to send to the MUD |
| `echo` | boolean | True to echo to output window |
| `queue` | boolean | True to use command queue, false for immediate |
| `log` | boolean | True to log to log file |
| `history` | boolean | True to add to command history |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eWorldClosed (30002): Not connected to MUD
  - eItemInUse (30063): Plugin is processing sent text

## Example

```lua
-- Send immediately, echo to output, don't log or add to history
SendSpecial("look", true, false, false, false)

```

```lua
-- Queue command, log it, but don't echo or add to history
SendSpecial("tell admin " .. msg, false, true, true, false)

```

## See Also

[[Send|Lua-API-0.0.0-dev-Send]], [[SendImmediate|Lua-API-0.0.0-dev-SendImmediate]], [[SendNoEcho|Lua-API-0.0.0-dev-SendNoEcho]], [[SendPush|Lua-API-0.0.0-dev-SendPush]]

---

*Source: `world_network.cpp` line 254*