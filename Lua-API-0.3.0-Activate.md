# Activate

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.Activate()
```

Activates (brings to front) the world's window.
Useful for drawing attention to important events.

## Example

```lua
-- Bring window to front on important event
function OnCombatStart()
    Activate()
    PlaySound("combat.wav")
end

```

## See Also

[[ActivateClient|Lua-API-0.3.0-ActivateClient]], [[FlashIcon|Lua-API-0.3.0-FlashIcon]]

---

*Source: `world_utilities.cpp` line 2782*