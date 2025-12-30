# Settings Functions

Functions for getting and setting world options.

**19 functions**

| Function | Description |
|----------|-------------|
| [AddFont](Lua-API-0.1.0-AddFont) | Adds a font file to the application's font database. |
| [GetAlphaOption](Lua-API-0.1.0-GetAlphaOption) | GetAlphaOption - Get a string option by name Lua signature: value = GetAlphaOption(option_name) Example: prefix = GetAlphaOption("script_prefix") |
| [GetAlphaOptionList](Lua-API-0.1.0-GetAlphaOptionList) | GetAlphaOptionList - Get list of all string option names Lua signature: list = GetAlphaOptionList() Example: for i, name in ipairs(GetAlphaOptionList()) do print(name) end |
| [GetCommand](Lua-API-0.1.0-GetCommand) | Gets the current text in the command input window. |
| [GetInfo](Lua-API-0.1.0-GetInfo) | Returns information about the current world, connection, or client. |
| [GetOption](Lua-API-0.1.0-GetOption) | GetOption - Get a world option by name Lua signature: value = GetOption(option_name) Example: enable_triggers = GetOption("enable_triggers") |
| [GetOptionList](Lua-API-0.1.0-GetOptionList) | GetOptionList - Get list of all numeric option names Lua signature: list = GetOptionList() Example: for i, name in ipairs(GetOptionList()) do print(name) end |
| [GetWorldName](Lua-API-0.1.0-GetWorldName) | Gets the world name. |
| [Repaint](Lua-API-0.1.0-Repaint) | Repaint - Trigger a UI repaint Lua signature: Repaint() Forces an immediate repaint of the active output view. |
| [SetAlphaOption](Lua-API-0.1.0-SetAlphaOption) | SetAlphaOption - Set a string option by name Lua signature: result = SetAlphaOption(option_name, value) Example: SetAlphaOption("script_prefix", "lua_") |
| [SetBackgroundImage](Lua-API-0.1.0-SetBackgroundImage) | SetBackgroundImage - Set background image Background/Foreground Image Support Sets a background image that is drawn behind all other content. |
| [SetCommand](Lua-API-0.1.0-SetCommand) | Sets the text in the command input window. |
| [SetCommandSelection](Lua-API-0.1.0-SetCommandSelection) | Sets the selection in the command input window. |
| [SetCommandWindowHeight](Lua-API-0.1.0-SetCommandWindowHeight) | SetCommandWindowHeight - Set command window height (stub implementation) TODO: Implement command window height control For now, just return success to allow aard_layout plugin to load |
| [SetCursor](Lua-API-0.1.0-SetCursor) | SetCursor - Set the mouse cursor shape Lua signature: code = SetCursor(cursor_type) Cursor types (from methods_output.cpp): -1 = No cursor (hide cursor) 0 = Arrow (normal) 1 = Hand (pointing hand) 2 = I-beam (text cursor) 3 = Cross 4 = Wait (hourglass) 5 = Up arrow 6 = Size NW-SE 7 = Size NE-SW 8 = Size E-W (horizontal) 9 = Size N-S (vertical) 10 = Size all (four-way arrows) 11 = No (forbidden - circle with slash) 12 = Help (question mark) |
| [SetOption](Lua-API-0.1.0-SetOption) | SetOption - Set a world option by name Lua signature: error_code = SetOption(option_name, value) plugin cannot write) |
| [SetScroll](Lua-API-0.1.0-SetScroll) | SetScroll(position, visible) Scrollbar Management (STUB IMPLEMENTATION) Sets the output window scroll position and scrollbar visibility. |
| [SetStatus](Lua-API-0.1.0-SetStatus) | SetStatus - Set the status bar text Lua signature: SetStatus(text) |
| [TextRectangle](Lua-API-0.1.0-TextRectangle) | TextRectangle - Configure the text rectangle for text display Text Rectangle Architecture Based on CMUSHclientDoc::TextRectangle() from methods_output.cpp Sets up a bounded rectangle within the output window where text is displayed. |

---

[[Back to API Index|Lua-API-0.1.0]]