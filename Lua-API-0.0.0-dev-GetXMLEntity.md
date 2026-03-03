# GetXMLEntity

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.GetXMLEntity(entity)
```

Returns the resolved character for a standard XML/HTML entity name.
Handles the built-in named entities (&amp;, &lt;, &gt;, &apos;, &quot;)
as well as numeric entities (&#65; = "A", &#x41; = "A").

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `entity` | string | Entity name without & and ; (e.g., "amp", "lt", "#65", "#x41") |

## Returns

**string**: Resolved character(s), or empty string if unknown

## Example

```lua
local lt = GetXMLEntity("lt")       -- Returns "<"
local amp = GetXMLEntity("amp")     -- Returns "&"
local A = GetXMLEntity("#65")       -- Returns "A" (decimal)
local B = GetXMLEntity("#x42")      -- Returns "B" (hex)

```

## See Also

[[GetEntity|Lua-API-0.0.0-dev-GetEntity]], [[SetEntity|Lua-API-0.0.0-dev-SetEntity]]

---

*Source: `world_output.cpp` line 1533*