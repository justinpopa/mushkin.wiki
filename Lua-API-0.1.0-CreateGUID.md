# CreateGUID

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.CreateGUID()
```

Creates a UUID/GUID in standard RFC 4122 format with dashes.
Suitable for unique identifiers, database keys, or tracking IDs.

## Returns

**string**: 36-character GUID: XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX

## Example

```lua
local guid = CreateGUID()
Note("New GUID: " .. guid)  -- e.g., "550E8400-E29B-41D4-A716-446655440000"

-- Use as unique database key
DatabaseExec(db, "INSERT INTO sessions (id) VALUES ('" .. guid .. "')")

```

## See Also

[[GetUniqueID|Lua-API-0.1.0-GetUniqueID]], [[GetUniqueNumber|Lua-API-0.1.0-GetUniqueNumber]]

---

*Source: `world_utilities.cpp` line 308*