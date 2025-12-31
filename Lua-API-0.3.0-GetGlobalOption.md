# GetGlobalOption

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.GetGlobalOption(name)
```

Gets a global application option value from the preferences database.
These are application-wide settings, not per-world options.



Common numeric options:

Common string options:

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Option name (case-insensitive) |

## Returns

**number|string|nil**: Option value or nil if not found
  - "AutoConnectWorlds": Auto-connect worlds on startup (0/1)
  - "ConfirmBeforeClosingWorld": Confirm before closing (0/1)
  - "AlwaysOnTop": Keep window on top (0/1)
  - "TrayIcon": Show system tray icon (0/1)
  - "SmoothScrolling": Enable smooth scrolling (0/1)
  - "DefaultLogFileDirectory": Default log file directory
  - "DefaultWorldFileDirectory": Default world file directory
  - "PluginsDirectory": Plugins directory path
  - "DefaultInputFont": Input font name
  - "DefaultOutputFont": Output font name

## Example

```lua
local logDir = GetGlobalOption("DefaultLogFileDirectory")
Note("Logs saved to: " .. (logDir or "not set"))

if GetGlobalOption("AutoConnectWorlds") == 1 then
    Note("Auto-connect is enabled")
end

```

## See Also

[[GetGlobalOptionList|Lua-API-0.3.0-GetGlobalOptionList]], [[GetOption|Lua-API-0.3.0-GetOption]], [[SetOption|Lua-API-0.3.0-SetOption]]

---

*Source: `world_utilities.cpp` line 387*