# SetChanged

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.SetChanged(changed)
```

Sets the document's modified flag.
When true, will prompt to save on exit.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `changed` | boolean, optional | true to mark as modified, false to mark as saved. Default: true |

## Example

```lua
-- Mark world as needing save
SetChanged(true)

-- Mark world as saved (suppress save prompt)
SetChanged(false)

```

## See Also

[[Save|Lua-API-0.3.0-Save]]

---

*Source: `world_utilities.cpp` line 3221*