# ActivateClient

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.ActivateClient()
```

Activates (brings to front) the main application window.
Similar to Activate() but focuses the entire application.

## Example

```lua
-- Alert user when they receive a tell
function OnTellReceived(sender, message)
    ActivateClient()
    FlashIcon()
    Note("Tell from " .. sender .. ": " .. message)
end

```

## See Also

[[Activate|Lua-API-0.3.0-Activate]], [[FlashIcon|Lua-API-0.3.0-FlashIcon]]

---

*Source: `world_utilities.cpp` line 2804*