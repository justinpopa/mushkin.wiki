# Output Functions

Functions for displaying text in the output window.

**36 functions**

| Function | Description |
|----------|-------------|
| [ANSI](Lua-API-0.0.0-dev-ANSI) | Generates an ANSI escape sequence string for the given code(s). |
| [AnsiNote](Lua-API-0.0.0-dev-AnsiNote) | Displays text containing ANSI escape codes in the output window, interpreting the codes to produce colored output. |
| [Bookmark](Lua-API-0.0.0-dev-Bookmark) | Sets or clears the bookmark flag on the specified output line. |
| [ColourNote](Lua-API-0.0.0-dev-ColourNote) | Displays colored text followed by a newline. |
| [ColourTell](Lua-API-0.0.0-dev-ColourTell) | Displays colored text WITHOUT a trailing newline. |
| [DeleteLines](Lua-API-0.0.0-dev-DeleteLines) | Deletes the specified number of lines from the end of the output buffer. |
| [DeleteOutput](Lua-API-0.0.0-dev-DeleteOutput) | Clears the entire output buffer, resetting the display to a blank state. |
| [GetEntity](Lua-API-0.0.0-dev-GetEntity) | Returns the value of a custom MXP entity defined with SetEntity() or via a <!ENTITY> definition received from the MUD server. |
| [GetLineInfo](Lua-API-0.0.0-dev-GetLineInfo) | Returns information about a specific line in the output buffer. |
| [GetNoteColourBack](Lua-API-0.0.0-dev-GetNoteColourBack) | Returns the effective note background color as RGB. |
| [GetNoteColourFore](Lua-API-0.0.0-dev-GetNoteColourFore) | Returns the effective note foreground color as RGB. |
| [GetRecentLines](Lua-API-0.0.0-dev-GetRecentLines) | Returns the most recent lines from the multiline trigger buffer as a single string with lines joined by newlines. |
| [GetXMLEntity](Lua-API-0.0.0-dev-GetXMLEntity) | Returns the resolved character for a standard XML/HTML entity name. |
| [Hyperlink](Lua-API-0.0.0-dev-Hyperlink) | Displays a clickable hyperlink in the output window. |
| [Info](Lua-API-0.0.0-dev-Info) | Appends text to the info bar. |
| [InfoBackground](Lua-API-0.0.0-dev-InfoBackground) | Sets the info bar background color by name. |
| [InfoClear](Lua-API-0.0.0-dev-InfoClear) | Clears all info bar content and resets formatting to defaults: - Text color: Black - Background color: White - Font: Courier New, 10pt, normal style Call this before building new info bar content to start fresh. |
| [InfoColour](Lua-API-0.0.0-dev-InfoColour) | Sets the info bar text color by name. |
| [InfoFont](Lua-API-0.0.0-dev-InfoFont) | Sets the info bar font family, size, and style. |
| [Note](Lua-API-0.0.0-dev-Note) | Displays text in the output window followed by a newline. |
| [NoteColour](Lua-API-0.0.0-dev-NoteColour) | Returns the current note color mode as an index. |
| [NoteColourName](Lua-API-0.0.0-dev-NoteColourName) | Sets the note colors by color name. |
| [NoteColourRGB](Lua-API-0.0.0-dev-NoteColourRGB) | Sets the note colors to specific RGB values. |
| [NoteHr](Lua-API-0.0.0-dev-NoteHr) | Outputs a horizontal rule (divider line) in the output window. |
| [NoteStyle](Lua-API-0.0.0-dev-NoteStyle) | Sets the text style for subsequent Note() and Tell() output. |
| [ResetStatusTime](Lua-API-0.0.0-dev-ResetStatusTime) | Resets the status-bar timestamp to the current date/time. |
| [SetEntity](Lua-API-0.0.0-dev-SetEntity) | Defines or updates a custom MXP entity. |
| [SetNoteColour](Lua-API-0.0.0-dev-SetNoteColour) | Sets the note color by index, switching out of RGB mode. |
| [SetNoteColourBack](Lua-API-0.0.0-dev-SetNoteColourBack) | Sets the note background color to a specific RGB value. |
| [SetNoteColourFore](Lua-API-0.0.0-dev-SetNoteColourFore) | Sets the note foreground color to a specific RGB value. |
| [SetSelection](Lua-API-0.0.0-dev-SetSelection) | Sets the current text selection in the output window. |
| [SetUnseenLines](Lua-API-0.0.0-dev-SetUnseenLines) | Overrides the "unseen lines" counter — the number of lines that have arrived since the user last scrolled to the bottom of the output window. |
| [ShowInfoBar](Lua-API-0.0.0-dev-ShowInfoBar) | Shows or hides the info bar. |
| [Simulate](Lua-API-0.0.0-dev-Simulate) | Processes text as if it were received from the MUD. |
| [Tell](Lua-API-0.0.0-dev-Tell) | Displays text in the output window WITHOUT a trailing newline. |
| [Transparency](Lua-API-0.0.0-dev-Transparency) | Sets the opacity of the world's top-level window. |

---

[[Back to API Index|Lua-API-0.0.0-dev]]