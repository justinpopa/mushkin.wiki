# GetQueue

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.GetQueue()
```

Returns a table of queued commands waiting to be sent.
Commands may be queued from speedwalking, pacing, or other sources.

## Returns

**table**: Array of command strings in queue (1-indexed)

## Example

```lua
-- Show queue status
local queue = GetQueue()
Note("Commands in queue: " .. #queue)
for i, cmd in ipairs(queue) do
    Note("  " .. i .. ": " .. cmd)
end

-- Check if queue is empty before adding more
if #GetQueue() == 0 then
    DoAfterSpecial(1, "check_status()", sendto.script)
end

```

## See Also

[[DoAfter|Lua-API-0.1.0-DoAfter]], [[DoAfterSpecial|Lua-API-0.1.0-DoAfterSpecial]], `Speedwalk`

---

*Source: `world_utilities.cpp` line 2197*