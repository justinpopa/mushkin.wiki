# Queue

**Category:** [[Command Functions|Lua-API-0.0.0-dev-Commands]]

```lua
world.Queue(message, echo)
```

Queues a command to be sent to the MUD. Commands in the queue are sent
one at a time with a delay between them (controlled by speedwalk delay
setting). This is useful for sending multiple commands without flooding
the MUD.

true)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `message` | string | Command text to queue for sending |
| `echo` | boolean | Whether to echo the command to output when sent (optional, defaults to |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eWorldClosed (30002): Not connected to MUD
  - eItemInUse (30063): Plugin is processing sent text

## Example

```lua
-- Queue multiple commands with automatic pacing
Queue("north")
Queue("east")
Queue("open door")
Queue("north")

```

```lua
-- Queue a silent command (not echoed to output)
Queue("password123", false)

```

## See Also

[[DiscardQueue|Lua-API-0.0.0-dev-DiscardQueue]], [[Send|Lua-API-0.0.0-dev-Send]], [[DoAfterSpecial|Lua-API-0.0.0-dev-DoAfterSpecial]]

---

*Source: `world_commands.cpp` line 15*