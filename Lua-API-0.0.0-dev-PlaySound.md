# PlaySound

**Category:** [[Sound Functions|Lua-API-0.0.0-dev-Sounds]]

```lua
world.PlaySound(buffer, filename, loop, volume, pan)
```

Plays a sound file in a specific buffer with full control.



Example:
world.PlaySound(1, "sounds/ding.wav", false, 0, 0)
world.PlaySound(0, "sounds/alert.wav", false, -50, 0)  -- auto-select buffer, half volume
world.PlaySound(2, "sounds/step.wav", false, 0, -100)  -- full left pan

---

*Source: `world_sounds.cpp` line 12*