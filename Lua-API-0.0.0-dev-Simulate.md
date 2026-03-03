# Simulate

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.Simulate(text)
```

Processes text as if it were received from the MUD. The text goes through
the full input pipeline: ANSI codes are interpreted, triggers are matched
and fired, and output appears in the main window.

Useful for testing triggers without connecting to a MUD, or for injecting
synthetic MUD output from scripts.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | Text to simulate (may include ANSI escape sequences and newlines) |

## Example

```lua
-- Test a trigger
Simulate("You have gained 100 experience points.\n")

```

```lua
-- Simulate colored output
Simulate("\027[1;31mCRITICAL HIT!\027[0m\n")

```

## See Also

[[AnsiNote|Lua-API-0.0.0-dev-AnsiNote]], [[Note|Lua-API-0.0.0-dev-Note]]

---

*Source: `world_output.cpp` line 366*