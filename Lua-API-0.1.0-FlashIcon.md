# FlashIcon

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.FlashIcon()
```

Flashes the application icon in the taskbar to get user attention.
Useful for alerting the user to important events when the window is minimized.

## Example

```lua
-- Alert on important tells
function OnTellReceived(sender, message)
    FlashIcon()
    PlaySound("tell.wav")
end

-- Alert when combat ends
function OnCombatEnd()
    FlashIcon()
end

```

## See Also

[[Activate|Lua-API-0.1.0-Activate]], [[ActivateClient|Lua-API-0.1.0-ActivateClient]]

---

*Source: `world_utilities.cpp` line 3465*