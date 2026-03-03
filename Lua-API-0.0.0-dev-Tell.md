# Tell

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.Tell(text, ...)
```

Displays text in the output window WITHOUT a trailing newline. Use this to
build up a line piece by piece, then finish with Note() or ColourNote().
Multiple arguments are concatenated together.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | Text to display (multiple args are concatenated) |

## Example

```lua
Tell("Loading")
Tell(".")
Tell(".")
Note("done!")  -- outputs: "Loading...done!" with newline

```

## See Also

[[Note|Lua-API-0.0.0-dev-Note]], [[ColourTell|Lua-API-0.0.0-dev-ColourTell]]

---

*Source: `world_output.cpp` line 92*