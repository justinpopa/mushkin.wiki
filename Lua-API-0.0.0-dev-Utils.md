# Utils Library

The utils.* library functions.

**45 functions**

| Function | Description |
|----------|-------------|
| [utils.activatenotepad](Lua-API-0.0.0-dev-utils-activatenotepad) | Lowercase alias for world.ActivateNotepad() for compatibility with original MUSHclient. |
| [utils.appendtonotepad](Lua-API-0.0.0-dev-utils-appendtonotepad) | Lowercase alias for world.AppendToNotepad() for compatibility with original MUSHclient. |
| [utils.callbackslist](Lua-API-0.0.0-dev-utils-callbackslist) | Returns a table of plugin callback names. |
| [utils.choose](Lua-API-0.0.0-dev-utils-choose) | Shows a combo box (dropdown) selection dialog. |
| [utils.colourcube](Lua-API-0.0.0-dev-utils-colourcube) | Sets the xterm 256-color cube mode. |
| [utils.colourpicker](Lua-API-0.0.0-dev-utils-colourpicker) | Shows a color picker dialog. |
| [utils.compress](Lua-API-0.0.0-dev-utils-compress) | Compresses data using zlib compression. |
| [utils.decompress](Lua-API-0.0.0-dev-utils-decompress) | Decompresses zlib-compressed data. |
| [utils.directorypicker](Lua-API-0.0.0-dev-utils-directorypicker) | Shows a directory picker dialog. |
| [utils.edit_distance](Lua-API-0.0.0-dev-utils-edit_distance) | Computes the Levenshtein edit distance between two strings. |
| [utils.editbox](Lua-API-0.0.0-dev-utils-editbox) | Shows a text input dialog. |
| [utils.filepicker](Lua-API-0.0.0-dev-utils-filepicker) | Shows a file picker dialog. |
| [utils.filterpicker](Lua-API-0.0.0-dev-utils-filterpicker) | Advanced file picker with filter callback. |
| [utils.fontpicker](Lua-API-0.0.0-dev-utils-fontpicker) | Opens a font selection dialog. |
| [utils.fromhex](Lua-API-0.0.0-dev-utils-fromhex) | Converts hexadecimal string to binary data. |
| [utils.functionargs](Lua-API-0.0.0-dev-utils-functionargs) | Returns a table of world API functions keyed by name, value is argument list. |
| [utils.functionlist](Lua-API-0.0.0-dev-utils-functionlist) | Returns a table of world API function names. |
| [utils.getfontfamilies](Lua-API-0.0.0-dev-utils-getfontfamilies) | Returns a table of available font families (font names). |
| [utils.glyph_available](Lua-API-0.0.0-dev-utils-glyph_available) | Checks if a font has a glyph for the given Unicode code point. |
| [utils.hash](Lua-API-0.0.0-dev-utils-hash) | Computes SHA-1 hash of a string and returns it as a 40-character hex string. |
| [utils.info](Lua-API-0.0.0-dev-utils-info) | Returns a table with system and application information. |
| [utils.infotypes](Lua-API-0.0.0-dev-utils-infotypes) | Returns a table mapping GetInfo type numbers to their descriptions. |
| [utils.listbox](Lua-API-0.0.0-dev-utils-listbox) | Shows a list selection dialog. |
| [utils.metaphone](Lua-API-0.0.0-dev-utils-metaphone) | Returns the Double Metaphone phonetic encoding of a word. |
| [utils.msgbox](Lua-API-0.0.0-dev-utils-msgbox) | Displays a message box dialog and returns the button clicked. |
| [utils.multilistbox](Lua-API-0.0.0-dev-utils-multilistbox) | Shows a multi-selection list dialog. |
| [utils.readdir](Lua-API-0.0.0-dev-utils-readdir) | Returns a table of files matching the wildcard pattern. |
| [utils.reload_global_prefs](Lua-API-0.0.0-dev-utils-reload_global_prefs) | Reloads global preferences from disk. |
| [utils.sendtofront](Lua-API-0.0.0-dev-utils-sendtofront) | Brings the main application window to the front. |
| [utils.setbackgroundcolour](Lua-API-0.0.0-dev-utils-setbackgroundcolour) | Sets the background color of the main frame/window. |
| [utils.shellexecute](Lua-API-0.0.0-dev-utils-shellexecute) | Opens a file, URL, or executes a command using the system's default application. |
| [utils.showdebugstatus](Lua-API-0.0.0-dev-utils-showdebugstatus) | Shows or hides the debug status window. |
| [utils.spellcheckdialog](Lua-API-0.0.0-dev-utils-spellcheckdialog) | Shows spell check dialog for a word. |
| [utils.split](Lua-API-0.0.0-dev-utils-split) | Splits a string by a delimiter pattern. |
| [utils.timer](Lua-API-0.0.0-dev-utils-timer) | Returns a high-resolution timestamp in seconds. |
| [utils.tohex](Lua-API-0.0.0-dev-utils-tohex) | Converts binary data to hexadecimal string. |
| [utils.trim](Lua-API-0.0.0-dev-utils-trim) | Removes leading and trailing whitespace from a string. |
| [utils.utf8decode](Lua-API-0.0.0-dev-utils-utf8decode) | Decodes a UTF-8 string to a table of Unicode codepoints. |
| [utils.utf8encode](Lua-API-0.0.0-dev-utils-utf8encode) | Encodes a sequence of Unicode codepoints to a UTF-8 string. |
| [utils.utf8len](Lua-API-0.0.0-dev-utils-utf8len) | Returns the number of UTF-8 characters in a string. |
| [utils.utf8lower](Lua-API-0.0.0-dev-utils-utf8lower) | Converts a UTF-8 string to lowercase. |
| [utils.utf8sub](Lua-API-0.0.0-dev-utils-utf8sub) | Extracts a substring using UTF-8 character positions (not byte positions). |
| [utils.utf8upper](Lua-API-0.0.0-dev-utils-utf8upper) | Converts a UTF-8 string to uppercase. |
| [utils.utf8valid](Lua-API-0.0.0-dev-utils-utf8valid) | Checks if a string is valid UTF-8. |
| [utils.xmlread](Lua-API-0.0.0-dev-utils-xmlread) | Parses XML string into a Lua table structure. |

---

[[Back to API Index|Lua-API-0.0.0-dev]]