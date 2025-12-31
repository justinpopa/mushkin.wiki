# ErrorDesc

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.ErrorDesc(code)
```

Returns a human-readable description for an error code.
Useful for debugging and displaying meaningful error messages.



Common error codes:

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `code` | number | Error code returned by API functions |

## Returns

**string**: Description of the error, or "Unknown error code: N"
  - 0 (eOK): No error
  - 9 (eTriggerNotFound): Trigger not found
  - 14 (eAliasNotFound): Alias not found
  - 25 (eTimerNotFound): Timer not found
  - 27 (eVariableNotFound): Variable not found
  - 30 (eBadParameter): Bad parameter
  - 32 (ePluginNotInstalled): Plugin not found
  - 34 (eMiniWindowNotFound): Miniwindow not found

## Example

```lua
local result = DeleteTrigger("nonexistent")
if result ~= error_code.eOK then
    Note("Error: " .. ErrorDesc(result))
    -- Output: "Error: Trigger not found"
end

```

## See Also

`error_code`

---

*Source: `world_utilities.cpp` line 1828*