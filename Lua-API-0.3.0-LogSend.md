# LogSend

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.LogSend(message, ...)
```

Sends a message to the MUD and logs it regardless of log_input setting.
Useful when you want to ensure specific important commands are always logged.
Multiple arguments are concatenated together.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `message` | string | Message(s) to send and log (concatenated) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eWorldClosed (30002): Not connected to MUD
  - eItemInUse (30063): Plugin is processing sent text

## Example

```lua
-- Always log important commands even if input logging is off
LogSend("say I need help!")

-- Log a command with values
LogSend("deposit ", gold_amount, " gold")

```

## See Also

[[Send|Lua-API-0.3.0-Send]], [[SetLogInput|Lua-API-0.3.0-SetLogInput]]

---

*Source: `world_utilities.cpp` line 3064*