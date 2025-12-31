# Utility Functions

General utility functions for string manipulation, encoding, etc.

**106 functions**

| Function | Description |
|----------|-------------|
| [Accelerator](Lua-API-0.3.0-Accelerator) | Registers a keyboard accelerator that executes a command. |
| [AcceleratorList](Lua-API-0.3.0-AcceleratorList) | Returns a table of all registered keyboard accelerators. |
| [AcceleratorTo](Lua-API-0.3.0-AcceleratorTo) | Registers a keyboard accelerator (hotkey) that executes a script. |
| [Activate](Lua-API-0.3.0-Activate) | Activates (brings to front) the world's window. |
| [ActivateClient](Lua-API-0.3.0-ActivateClient) | Activates (brings to front) the main application window. |
| [AddSpellCheckWord](Lua-API-0.3.0-AddSpellCheckWord) | Adds word to spell check dictionary (deprecated - spell check removed). |
| [utils.base64decode](Lua-API-0.3.0-utils-base64decode) | Decodes a Base64-encoded string back to its original form. |
| [Base64Decode](Lua-API-0.3.0-Base64Decode) | Decodes a Base64-encoded string. |
| [utils.base64encode](Lua-API-0.3.0-utils-base64encode) | Encodes text to Base64 format. |
| [Base64Encode](Lua-API-0.3.0-Base64Encode) | Encodes text to Base64 format. |
| [BlendPixel](Lua-API-0.3.0-BlendPixel) | Blends two pixels using one of 64 blend modes. |
| [ChangeDir](Lua-API-0.3.0-ChangeDir) | Changes the current working directory for the application. |
| [CreateGUID](Lua-API-0.3.0-CreateGUID) | Creates a UUID/GUID in standard RFC 4122 format with dashes. |
| [Debug](Lua-API-0.3.0-Debug) | Executes a debug command. |
| [DeleteCommandHistory](Lua-API-0.3.0-DeleteCommandHistory) | Clears all command history. |
| [DeleteGroup](Lua-API-0.3.0-DeleteGroup) | Deletes all triggers, aliases, and timers in a named group. |
| [EditDistance](Lua-API-0.3.0-EditDistance) | Calculates the Damerau-Levenshtein edit distance between two strings. |
| [EnableGroup](Lua-API-0.3.0-EnableGroup) | Enables or disables all triggers, aliases, and timers in a named group. |
| [ErrorDesc](Lua-API-0.3.0-ErrorDesc) | Returns a human-readable description for an error code. |
| [EvaluateSpeedwalk](Lua-API-0.3.0-EvaluateSpeedwalk) | Parses speedwalk notation and expands it to individual movement commands. |
| [Execute](Lua-API-0.3.0-Execute) | Executes a command as if typed by the user. |
| [ExportXML](Lua-API-0.3.0-ExportXML) | Exports triggers, aliases, timers, and variables to an XML string. |
| [FilterPixel](Lua-API-0.3.0-FilterPixel) | Applies a filter operation to a single pixel. |
| [FixupEscapeSequences](Lua-API-0.3.0-FixupEscapeSequences) | Converts C-style escape sequences to actual characters. |
| [FixupHTML](Lua-API-0.3.0-FixupHTML) | HTML entity encoding - converts special characters to HTML entities to prevent XSS vulnerabilities and ensure proper display. |
| [FlashIcon](Lua-API-0.3.0-FlashIcon) | Flashes the application icon in the taskbar to get user attention. |
| [GetAliasWildcard](Lua-API-0.3.0-GetAliasWildcard) | Returns the value of a wildcard from the last alias match. |
| [GetClipboard](Lua-API-0.3.0-GetClipboard) | Returns the current contents of the system clipboard as a string. |
| [GetCommandList](Lua-API-0.3.0-GetCommandList) | Returns a table of recent commands from history. |
| [GetEchoInput](Lua-API-0.3.0-GetEchoInput) | Returns whether input echoing is enabled. |
| [GetGlobalOption](Lua-API-0.3.0-GetGlobalOption) | Gets a global application option value from the preferences database. |
| [GetGlobalOptionList](Lua-API-0.3.0-GetGlobalOptionList) | Returns a list of all available global option names. |
| [GetHostAddress](Lua-API-0.3.0-GetHostAddress) | Looks up IP addresses for a given hostname (DNS resolution). |
| [GetHostName](Lua-API-0.3.0-GetHostName) | Looks up hostname for a given IP address (reverse DNS lookup). |
| [GetLogInput](Lua-API-0.3.0-GetLogInput) | Returns whether input logging is enabled. |
| [GetLogNotes](Lua-API-0.3.0-GetLogNotes) | Returns whether notes logging is enabled. |
| [GetLogOutput](Lua-API-0.3.0-GetLogOutput) | Returns whether MUD output logging is enabled. |
| [GetMainWindowPosition](Lua-API-0.3.0-GetMainWindowPosition) | Gets the main window position and size. |
| [GetNotes](Lua-API-0.3.0-GetNotes) | Returns the world's notes/comments text. |
| [GetQueue](Lua-API-0.3.0-GetQueue) | Returns a table of queued commands waiting to be sent. |
| [GetScriptTime](Lua-API-0.3.0-GetScriptTime) | Returns the total time spent executing scripts in seconds. |
| [GetSpeedWalkDelay](Lua-API-0.3.0-GetSpeedWalkDelay) | Returns the speedwalk delay in milliseconds. |
| [GetTrace](Lua-API-0.3.0-GetTrace) | Returns the current trace setting. |
| [GetTriggerWildcard](Lua-API-0.3.0-GetTriggerWildcard) | Returns the value of a wildcard from the last trigger match. |
| [GetUdpPort](Lua-API-0.3.0-GetUdpPort) | Gets a UDP port number (deprecated - UDP support removed). |
| [GetUniqueID](Lua-API-0.3.0-GetUniqueID) | Returns a 24-character unique hex ID suitable for plugin IDs. |
| [GetUniqueNumber](Lua-API-0.3.0-GetUniqueNumber) | Returns a unique number based on timestamp and counter. |
| [GetWorldID](Lua-API-0.3.0-GetWorldID) | Returns the unique identifier (GUID) for this world. |
| [GetWorldIdList](Lua-API-0.3.0-GetWorldIdList) | Returns a table of all open world IDs. |
| [GetWorldList](Lua-API-0.3.0-GetWorldList) | Returns a table of all open world names. |
| [GetWorldWindowPosition](Lua-API-0.3.0-GetWorldWindowPosition) | Gets the world window position and size. |
| [GetWorldWindowPositionX](Lua-API-0.3.0-GetWorldWindowPositionX) | Gets the position of a specific world window. |
| [Hash](Lua-API-0.3.0-Hash) | Computes SHA-256 hash of text and returns it as a hex string. |
| [ImportXML](Lua-API-0.3.0-ImportXML) | Imports triggers, aliases, timers, and variables from an XML string. |
| [LogSend](Lua-API-0.3.0-LogSend) | Sends a message to the MUD and logs it regardless of log_input setting. |
| [MakeRegularExpression](Lua-API-0.3.0-MakeRegularExpression) | Converts literal text to a regular expression by escaping special regex metacharacters. |
| [utils.md5](Lua-API-0.3.0-utils-md5) | Computes MD5 hash of text and returns it as a hex string. |
| [Menu](Lua-API-0.3.0-Menu) | Displays a popup menu at the cursor position and returns the selected item. |
| [Metaphone](Lua-API-0.3.0-Metaphone) | Computes metaphone phonetic encoding (deprecated - spell check removed). |
| [MoveMainWindow](Lua-API-0.3.0-MoveMainWindow) | Moves and resizes the main application window. |
| [MoveWorldWindow](Lua-API-0.3.0-MoveWorldWindow) | Moves and resizes the world window. |
| [MoveWorldWindowX](Lua-API-0.3.0-MoveWorldWindowX) | Moves a specific world window. |
| [MtRand](Lua-API-0.3.0-MtRand) | Returns a random number from the Mersenne Twister RNG. |
| [MtSrand](Lua-API-0.3.0-MtSrand) | Seeds the Mersenne Twister random number generator. |
| [OpenBrowser](Lua-API-0.3.0-OpenBrowser) | Opens a URL in the system's default web browser. |
| [PasteCommand](Lua-API-0.3.0-PasteCommand) | Pastes text into the command input at the current cursor position. |
| [Pause](Lua-API-0.3.0-Pause) | Pauses or resumes output display (freeze mode). |
| [PushCommand](Lua-API-0.3.0-PushCommand) | Gets the current command from the input field, adds it to history, clears the input field, and returns the command text. |
| [Redraw](Lua-API-0.3.0-Redraw) | Forces a redraw of all views and miniwindows. |
| [RemoveBacktracks](Lua-API-0.3.0-RemoveBacktracks) | Removes redundant back-and-forth movements from a speedwalk string. |
| [Replace](Lua-API-0.3.0-Replace) | Replaces occurrences of a substring with another string. |
| [ResetIP](Lua-API-0.3.0-ResetIP) | Resets IP address cache (deprecated - proxy support removed). |
| [ReverseSpeedwalk](Lua-API-0.3.0-ReverseSpeedwalk) | Reverses a speedwalk string to create the return path. |
| [Save](Lua-API-0.3.0-Save) | Saves the current world to disk. |
| [SelectCommand](Lua-API-0.3.0-SelectCommand) | Selects all text in the command input window. |
| [SetBackgroundColour](Lua-API-0.3.0-SetBackgroundColour) | Sets the output window background color. |
| [SetChanged](Lua-API-0.3.0-SetChanged) | Sets the document's modified flag. |
| [SetClipboard](Lua-API-0.3.0-SetClipboard) | Sets the system clipboard contents to the specified text. |
| [SetEchoInput](Lua-API-0.3.0-SetEchoInput) | Enables or disables input echoing. |
| [SetForegroundImage](Lua-API-0.3.0-SetForegroundImage) | Sets a foreground image overlay that is drawn on top of everything. |
| [SetFrameBackgroundColour](Lua-API-0.3.0-SetFrameBackgroundColour) | Sets the frame background color. |
| [SetInputFont](Lua-API-0.3.0-SetInputFont) | Sets the command input font. |
| [SetLogInput](Lua-API-0.3.0-SetLogInput) | Enables or disables input logging. |
| [SetLogNotes](Lua-API-0.3.0-SetLogNotes) | Enables or disables notes logging. |
| [SetLogOutput](Lua-API-0.3.0-SetLogOutput) | Enables or disables MUD output logging. |
| [SetMainTitle](Lua-API-0.3.0-SetMainTitle) | Sets the main application window title. |
| [SetNotes](Lua-API-0.3.0-SetNotes) | Sets the world's notes/comments text. |
| [SetOutputFont](Lua-API-0.3.0-SetOutputFont) | Sets the output window font. |
| [SetSpeedWalkDelay](Lua-API-0.3.0-SetSpeedWalkDelay) | Sets the speedwalk delay in milliseconds. |
| [SetTitle](Lua-API-0.3.0-SetTitle) | Sets the world window/tab title. |
| [SetToolBarPosition](Lua-API-0.3.0-SetToolBarPosition) | Sets toolbar position. |
| [SetTrace](Lua-API-0.3.0-SetTrace) | Enables or disables trace mode. |
| [SetWorldWindowStatus](Lua-API-0.3.0-SetWorldWindowStatus) | Sets the world window state (normal, minimized, maximized). |
| [utils.sha256](Lua-API-0.3.0-utils-sha256) | Computes SHA-256 hash of text and returns it as a hex string. |
| [ShiftTabCompleteItem](Lua-API-0.3.0-ShiftTabCompleteItem) | Adds or manages items for the Shift+Tab completion menu. |
| [SpellCheck](Lua-API-0.3.0-SpellCheck) | Spell checks text (deprecated - spell check removed). |
| [SpellCheckCommand](Lua-API-0.3.0-SpellCheckCommand) | Spell checks command input (deprecated - spell check removed). |
| [SpellCheckDlg](Lua-API-0.3.0-SpellCheckDlg) | Shows spell check dialog (deprecated - spell check removed). |
| [StripANSI](Lua-API-0.3.0-StripANSI) | Strips ANSI escape sequences from text. |
| [Trace](Lua-API-0.3.0-Trace) | Returns the current trace setting. |
| [TraceOut](Lua-API-0.3.0-TraceOut) | Outputs a message to the trace output (if tracing is enabled). |
| [TranslateDebug](Lua-API-0.3.0-TranslateDebug) | Calls a Debug function in a translator Lua script (if loaded). |
| [Trim](Lua-API-0.3.0-Trim) | Removes leading and trailing whitespace from text. |
| [UdpListen](Lua-API-0.3.0-UdpListen) | Listens for UDP packets (deprecated - UDP support removed). |
| [UdpPortList](Lua-API-0.3.0-UdpPortList) | Lists UDP listening ports (deprecated - UDP support removed). |
| [UdpSend](Lua-API-0.3.0-UdpSend) | Sends a UDP packet (deprecated - UDP support removed). |

---

[[Back to API Index|Lua-API-0.3.0]]