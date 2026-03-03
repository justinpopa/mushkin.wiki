# GetSoundStatus

**Category:** [[Sound Functions|Lua-API-0.0.0-dev-Sounds]]

```lua
world.GetSoundStatus(buffer)
```

Query the status of a sound buffer.


-2: Buffer is free (no sound loaded)
-1: Buffer out of range
0: Sound is not playing
1: Sound is playing but not looping
2: Sound is playing and looping

Example:
status = world.GetSoundStatus(1)
if status == 1 then print("Sound playing") end
if status == 2 then print("Sound looping") end

---

*Source: `world_sounds.cpp` line 140*