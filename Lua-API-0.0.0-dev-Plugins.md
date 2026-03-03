# Plugin Functions

Functions for inter-plugin communication and plugin management.

**16 functions**

| Function | Description |
|----------|-------------|
| [BroadcastPlugin](Lua-API-0.0.0-dev-BroadcastPlugin) | Sends a message to all enabled plugins (publish/subscribe pattern). |
| [CallPlugin](Lua-API-0.0.0-dev-CallPlugin) | Calls a function in another plugin's Lua environment. |
| [EnablePlugin](Lua-API-0.0.0-dev-EnablePlugin) | Enables or disables a plugin. |
| [GetPluginID](Lua-API-0.0.0-dev-GetPluginID) | Returns the GUID (unique identifier) of the current plugin. |
| [GetPluginInfo](Lua-API-0.0.0-dev-GetPluginInfo) | Retrieves metadata about a plugin. |
| [GetPluginList](Lua-API-0.0.0-dev-GetPluginList) | Returns a list of all installed plugin GUIDs. |
| [GetPluginName](Lua-API-0.0.0-dev-GetPluginName) | Returns the human-readable name of the current plugin as defined in the plugin's XML file. |
| [GetPluginVariable](Lua-API-0.0.0-dev-GetPluginVariable) | Retrieves a variable's value from another plugin's variable storage. |
| [GetPluginVariableList](Lua-API-0.0.0-dev-GetPluginVariableList) | Returns a list of all variable names stored in another plugin. |
| [IsPluginInstalled](Lua-API-0.0.0-dev-IsPluginInstalled) | Checks whether a plugin with the given GUID is installed (regardless of whether it's enabled or disabled). |
| [LoadPlugin](Lua-API-0.0.0-dev-LoadPlugin) | Loads a plugin from an XML file. |
| [PluginSupports](Lua-API-0.0.0-dev-PluginSupports) | Checks if a plugin has a specific function defined in its Lua environment. |
| [ReloadPlugin](Lua-API-0.0.0-dev-ReloadPlugin) | Unloads and reloads a plugin from its original file. |
| [SaveState](Lua-API-0.0.0-dev-SaveState) | Saves the current plugin's variables and state to its state file. |
| [SendPkt](Lua-API-0.0.0-dev-SendPkt) | Sends raw bytes directly to the MUD server without any processing. |
| [UnloadPlugin](Lua-API-0.0.0-dev-UnloadPlugin) | Unloads and removes a plugin from memory. |

---

[[Back to API Index|Lua-API-0.0.0-dev]]