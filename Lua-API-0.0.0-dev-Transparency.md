# Transparency

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.Transparency(key, amount)
```

Sets the opacity of the world's top-level window.

The `key` parameter exists for MUSHclient API compatibility (color-keyed
transparency) but is ignored under Qt, which only supports alpha-channel
opacity.  `amount` is clamped to [0, 255] where 0 is fully transparent and
255 is fully opaque.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `key` | integer | Ignored (color-key, not supported under Qt) |
| `amount` | integer | Opacity in [0, 255] |

## Returns

**boolean**: true if the window was found and opacity was set, false otherwise

## Example

```lua
Transparency(0, 200)  -- set window to ~78% opacity
Transparency(0, 255)  -- fully opaque (default)
```

---

*Source: `world_output.cpp` line 1832*