# Settings Functions

Functions for getting and setting world options.

**20 functions**

| Function | Description |
|----------|-------------|
| [AddFont](Lua-API-0.0.0-dev-AddFont) | Adds a font file to the application's font database. |
| [GetAlphaOption](Lua-API-0.0.0-dev-GetAlphaOption) | GetAlphaOption - Get a string option by name Lua signature: value = GetAlphaOption(option_name) Example: prefix = GetAlphaOption("script_prefix") |
| [GetAlphaOptionList](Lua-API-0.0.0-dev-GetAlphaOptionList) | GetAlphaOptionList - Get list of all string option names Lua signature: list = GetAlphaOptionList() Example: for i, name in ipairs(GetAlphaOptionList()) do print(name) end |
| [GetCurrentValue](Lua-API-0.0.0-dev-GetCurrentValue) | GetCurrentValue - Get current value of any option by name Lua signature: value = GetCurrentValue(option_name) Unified wrapper that searches both numeric and alpha tables. |
| [GetDefaultValue](Lua-API-0.0.0-dev-GetDefaultValue) | GetDefaultValue - Get the default value of any option by name Lua signature: value = GetDefaultValue(option_name) Returns the hardcoded default from the options table metadata. |
| [GetInfo](Lua-API-0.0.0-dev-GetInfo) | Returns information about the current world, connection, or client. |
| [GetLoadedValue](Lua-API-0.0.0-dev-GetLoadedValue) | GetLoadedValue - Get the value of an option as it was when last loaded from disk Lua signature: value = GetLoadedValue(option_name) Returns the snapshot taken after XML load completed. |
| [GetOption](Lua-API-0.0.0-dev-GetOption) | GetOption - Get a world option by name Lua signature: value = GetOption(option_name) Example: enable_triggers = GetOption("enable_triggers") |
| [GetOptionList](Lua-API-0.0.0-dev-GetOptionList) | GetOptionList - Get list of all numeric option names Lua signature: list = GetOptionList() Example: for i, name in ipairs(GetOptionList()) do print(name) end |
| [Repaint](Lua-API-0.0.0-dev-Repaint) | Repaint - Trigger a UI repaint Lua signature: Repaint() Forces an immediate repaint of the active output view. |
| [SetAlphaOption](Lua-API-0.0.0-dev-SetAlphaOption) | SetAlphaOption - Set a string option by name Lua signature: result = SetAlphaOption(option_name, value) Example: SetAlphaOption("script_prefix", "lua_") |
| [SetBackgroundImage](Lua-API-0.0.0-dev-SetBackgroundImage) | SetBackgroundImage - Set background image Background/Foreground Image Support Sets a background image that is drawn behind all other content. |
| [SetCommand](Lua-API-0.0.0-dev-SetCommand) | Sets the text in the command input window. |
| [SetCommandSelection](Lua-API-0.0.0-dev-SetCommandSelection) | Sets the selection in the command input window. |
| [SetCommandWindowHeight](Lua-API-0.0.0-dev-SetCommandWindowHeight) | SetCommandWindowHeight - Set command window height (stub implementation) TODO: Implement command window height control For now, just return success to allow aard_layout plugin to load |
| [SetCursor](Lua-API-0.0.0-dev-SetCursor) | SetCursor - Set the mouse cursor shape Lua signature: code = SetCursor(cursor_type) Cursor types (from methods_output.cpp): -1 = No cursor (hide cursor) 0 = Arrow (normal) 1 = Hand (pointing hand) 2 = I-beam (text cursor) 3 = Cross 4 = Wait (hourglass) 5 = Up arrow 6 = Size NW-SE 7 = Size NE-SW 8 = Size E-W (horizontal) 9 = Size N-S (vertical) 10 = Size all (four-way arrows) 11 = No (forbidden - circle with slash) 12 = Help (question mark) |
| [SetOption](Lua-API-0.0.0-dev-SetOption) | SetOption - Set a world option by name Lua signature: error_code = SetOption(option_name, value) plugin cannot write) |
| [SetScroll](Lua-API-0.0.0-dev-SetScroll) | SetScroll(position, visible) Scrollbar Management (STUB IMPLEMENTATION) Sets the output window scroll position and scrollbar visibility. |
| [SetStatus](Lua-API-0.0.0-dev-SetStatus) | SetStatus - Set the status bar text Lua signature: SetStatus(text) |
| [TextRectangle](Lua-API-0.0.0-dev-TextRectangle) | TextRectangle - Configure the text rectangle for text display Text Rectangle Architecture Based on CMUSHclientDoc::TextRectangle() from methods_output.cpp Sets up a bounded rectangle within the output window where text is displayed. |

---

[[Back to API Index|Lua-API-0.0.0-dev]]