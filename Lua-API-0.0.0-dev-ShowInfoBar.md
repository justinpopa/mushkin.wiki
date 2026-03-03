# ShowInfoBar

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.ShowInfoBar(visible)
```

Shows or hides the info bar. The info bar retains its content when hidden,
so you can hide it temporarily and show it again with the same content.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `visible` | boolean | True to show the info bar, false to hide it |

## Example

```lua
-- Toggle info bar visibility
local isVisible = GetInfo(280)  -- hypothetical info type for visibility
ShowInfoBar(not isVisible)

```

```lua
-- Hide info bar during combat, show after
ShowInfoBar(false)
-- ... combat happens ...
ShowInfoBar(true)

```

## See Also

[[Info|Lua-API-0.0.0-dev-Info]], [[InfoClear|Lua-API-0.0.0-dev-InfoClear]]

---

*Source: `world_output.cpp` line 1457*