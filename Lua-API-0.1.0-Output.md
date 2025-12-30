# Output Functions

Functions for displaying text in the output window.

**30 functions**

| Function | Description |
|----------|-------------|
| [ANSI](Lua-API-0.1.0-ANSI) | Generates an ANSI escape sequence string for the given code(s). |
| [AnsiNote](Lua-API-0.1.0-AnsiNote) | Displays text containing ANSI escape codes in the output window, interpreting the codes to produce colored output. |
| [ColourNote](Lua-API-0.1.0-ColourNote) | Displays colored text followed by a newline. |
| [ColourTell](Lua-API-0.1.0-ColourTell) | Displays colored text WITHOUT a trailing newline. |
| [GetLineInfo](Lua-API-0.1.0-GetLineInfo) | Returns information about a specific line in the output buffer. |
| [GetNoteColourBack](Lua-API-0.1.0-GetNoteColourBack) | Returns the effective note background color as RGB. |
| [GetNoteColourFore](Lua-API-0.1.0-GetNoteColourFore) | Returns the effective note foreground color as RGB. |
| [GetNoteStyle](Lua-API-0.1.0-GetNoteStyle) | Returns the current note text style as a bitfield. |
| [GetRecentLines](Lua-API-0.1.0-GetRecentLines) | Returns the most recent lines from the multiline trigger buffer as a single string with lines joined by newlines. |
| [GetStyleInfo](Lua-API-0.1.0-GetStyleInfo) | Returns information about a specific style run within a line. |
| [Hyperlink](Lua-API-0.1.0-Hyperlink) | Displays a clickable hyperlink in the output window. |
| [Info](Lua-API-0.1.0-Info) | Appends text to the info bar. |
| [InfoBackground](Lua-API-0.1.0-InfoBackground) | Sets the info bar background color by name. |
| [InfoClear](Lua-API-0.1.0-InfoClear) | Clears all info bar content and resets formatting to defaults: - Text color: Black - Background color: White - Font: Courier New, 10pt, normal style Call this before building new info bar content to start fresh. |
| [InfoColour](Lua-API-0.1.0-InfoColour) | Sets the info bar text color by name. |
| [InfoFont](Lua-API-0.1.0-InfoFont) | Sets the info bar font family, size, and style. |
| [Note](Lua-API-0.1.0-Note) | Displays text in the output window followed by a newline. |
| [NoteColour](Lua-API-0.1.0-NoteColour) | Returns the current note color mode as an index. |
| [NoteColourBack](Lua-API-0.1.0-NoteColourBack) | Returns the raw note background color as an RGB integer. |
| [NoteColourFore](Lua-API-0.1.0-NoteColourFore) | Returns the raw note foreground color as an RGB integer. |
| [NoteColourName](Lua-API-0.1.0-NoteColourName) | Sets the note colors by color name. |
| [NoteColourRGB](Lua-API-0.1.0-NoteColourRGB) | Sets the note colors to specific RGB values. |
| [NoteHr](Lua-API-0.1.0-NoteHr) | Outputs a horizontal rule (divider line) in the output window. |
| [NoteStyle](Lua-API-0.1.0-NoteStyle) | Sets the text style for subsequent Note() and Tell() output. |
| [SetNoteColour](Lua-API-0.1.0-SetNoteColour) | Sets the note color by index, switching out of RGB mode. |
| [SetNoteColourBack](Lua-API-0.1.0-SetNoteColourBack) | Sets the note background color to a specific RGB value. |
| [SetNoteColourFore](Lua-API-0.1.0-SetNoteColourFore) | Sets the note foreground color to a specific RGB value. |
| [ShowInfoBar](Lua-API-0.1.0-ShowInfoBar) | Shows or hides the info bar. |
| [Simulate](Lua-API-0.1.0-Simulate) | Processes text as if it were received from the MUD. |
| [Tell](Lua-API-0.1.0-Tell) | Displays text in the output window WITHOUT a trailing newline. |

---

[[Back to API Index|Lua-API-0.1.0]]