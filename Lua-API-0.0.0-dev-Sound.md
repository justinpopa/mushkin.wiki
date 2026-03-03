# Sound

**Category:** [[Sound Functions|Lua-API-0.0.0-dev-Sounds]]

```lua
world.Sound(filename)
```

Simple sound playback - plays a sound file in the first available buffer.
Uses default settings: no loop, full volume, center panning.



Example:
result = world.Sound("sounds/alert.wav")
if result == 0 then print("Sound played successfully") end

---

*Source: `world_sounds.cpp` line 74*