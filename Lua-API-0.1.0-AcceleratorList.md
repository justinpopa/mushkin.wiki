# AcceleratorList

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.AcceleratorList()
```

Returns a table of all registered keyboard accelerators.
Includes accelerators from all plugins and the world itself.

## Returns

**table**: Array of strings describing each accelerator:
  - Format: "Key = Command" for sendto.execute accelerators
  - Format: "Key = Command\t[sendto]" for other types

## Example

```lua
-- List all accelerators
local accel = AcceleratorList()
Note("Registered accelerators: " .. #accel)
for i, v in ipairs(accel) do
    Note("  " .. v)
end

-- Output might show:
-- Registered accelerators: 4
--   F1 = look
--   F2 = inventory
--   Ctrl+F5 = doHealing()	[12]
--   PageUp = scroll up	[1]

```

## See Also

[[Accelerator|Lua-API-0.1.0-Accelerator]], [[AcceleratorTo|Lua-API-0.1.0-AcceleratorTo]]

---

*Source: `world_utilities.cpp` line 730*