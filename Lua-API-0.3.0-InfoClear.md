# InfoClear

**Category:** [[Output Functions|Lua-API-0.3.0-Output]]

```lua
world.InfoClear()
```

Clears all info bar content and resets formatting to defaults:
- Text color: Black
- Background color: White
- Font: Courier New, 10pt, normal style

Call this before building new info bar content to start fresh.

## Example

```lua
-- Update info bar with new stats
InfoClear()
InfoColour("darkgreen")
Info("HP: " .. hp .. "/" .. maxHp)

```

## See Also

[[Info|Lua-API-0.3.0-Info]], [[InfoColour|Lua-API-0.3.0-InfoColour]], [[InfoBackground|Lua-API-0.3.0-InfoBackground]]

---

*Source: `world_output.cpp` line 1225*