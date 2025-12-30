# NoteHr

**Category:** [[Output Functions|Lua-API-0.1.0-Output]]

```lua
world.NoteHr()
```

Outputs a horizontal rule (divider line) in the output window. The rule
spans the full width of the output area and is rendered using the current
note colors.

## Example

```lua
Note("Section 1 content")
NoteHr()
Note("Section 2 content")

```

## See Also

[[Note|Lua-API-0.1.0-Note]], [[ColourNote|Lua-API-0.1.0-ColourNote]]

---

*Source: `world_output.cpp` line 1169*