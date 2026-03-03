# Trigger Functions

Functions for creating and managing triggers.

**17 functions**

| Function | Description |
|----------|-------------|
| [AddTrigger](Lua-API-0.0.0-dev-AddTrigger) | Creates a new trigger that matches incoming MUD output and performs an action. |
| [AddTriggerEx](Lua-API-0.0.0-dev-AddTriggerEx) | Extended version of AddTrigger with all parameters required. |
| [DeleteTemporaryTriggers](Lua-API-0.0.0-dev-DeleteTemporaryTriggers) | Deletes all triggers that were created with the eTemporary flag. |
| [DeleteTrigger](Lua-API-0.0.0-dev-DeleteTrigger) | Permanently removes a trigger from the world. |
| [DeleteTriggerGroup](Lua-API-0.0.0-dev-DeleteTriggerGroup) | Permanently deletes all triggers that belong to a named group. |
| [EnableTrigger](Lua-API-0.0.0-dev-EnableTrigger) | Enables or disables a trigger without deleting it. |
| [EnableTriggerGroup](Lua-API-0.0.0-dev-EnableTriggerGroup) | Enables or disables all triggers that belong to a named group. |
| [GetPluginTriggerInfo](Lua-API-0.0.0-dev-GetPluginTriggerInfo) | Gets specific information about a trigger in another plugin. |
| [GetPluginTriggerList](Lua-API-0.0.0-dev-GetPluginTriggerList) | Returns an array of all trigger names defined in a specific plugin. |
| [GetPluginTriggerOption](Lua-API-0.0.0-dev-GetPluginTriggerOption) | Gets an option value for a trigger in another plugin. |
| [GetTrigger](Lua-API-0.0.0-dev-GetTrigger) | Retrieves complete details about a trigger including its pattern, response text, flags, colors, and script. |
| [GetTriggerInfo](Lua-API-0.0.0-dev-GetTriggerInfo) | Gets specific information about a trigger using numeric info type codes. |
| [GetTriggerList](Lua-API-0.0.0-dev-GetTriggerList) | Returns an array of all trigger names defined in the current world. |
| [GetTriggerOption](Lua-API-0.0.0-dev-GetTriggerOption) | Gets an option value for a trigger using named option strings. |
| [IsTrigger](Lua-API-0.0.0-dev-IsTrigger) | Checks whether a trigger with the given name exists in the current world. |
| [SetTriggerOption](Lua-API-0.0.0-dev-SetTriggerOption) | Sets an option value for a trigger using named option strings. |
| [StopEvaluatingTriggers](Lua-API-0.0.0-dev-StopEvaluatingTriggers) | Stops evaluating triggers for the current line of MUD output. |

---

[[Back to API Index|Lua-API-0.0.0-dev]]