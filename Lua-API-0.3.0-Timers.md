# Timer Functions

Functions for creating and managing timers.

**21 functions**

| Function | Description |
|----------|-------------|
| [AddTimer](Lua-API-0.3.0-AddTimer) | Creates a new timer that fires after an interval or at a specific time. |
| [DeleteTemporaryTimers](Lua-API-0.3.0-DeleteTemporaryTimers) | Deletes all timers that were created with the eTimerTemporary flag. |
| [DeleteTimer](Lua-API-0.3.0-DeleteTimer) | Permanently removes a timer from the world. |
| [DeleteTimerGroup](Lua-API-0.3.0-DeleteTimerGroup) | Permanently deletes all timers that belong to a named group. |
| [DoAfter](Lua-API-0.3.0-DoAfter) | Creates a temporary one-shot timer that sends text to the MUD after a delay. |
| [DoAfterNote](Lua-API-0.3.0-DoAfterNote) | Creates a temporary one-shot timer that displays a note after a delay. |
| [DoAfterSpecial](Lua-API-0.3.0-DoAfterSpecial) | Creates a temporary one-shot timer with a specified destination. |
| [DoAfterSpeedWalk](Lua-API-0.3.0-DoAfterSpeedWalk) | Creates a temporary one-shot timer that executes a speedwalk after a delay. |
| [EnableTimer](Lua-API-0.3.0-EnableTimer) | Enables or disables a timer without deleting it. |
| [EnableTimerGroup](Lua-API-0.3.0-EnableTimerGroup) | Enables or disables all timers that belong to a named group. |
| [GetPluginTimerInfo](Lua-API-0.3.0-GetPluginTimerInfo) | Gets specific information about a timer in another plugin. |
| [GetPluginTimerList](Lua-API-0.3.0-GetPluginTimerList) | Returns an array of all timer names defined in a specific plugin. |
| [GetPluginTimerOption](Lua-API-0.3.0-GetPluginTimerOption) | Gets an option value for a timer in another plugin. |
| [GetTimer](Lua-API-0.3.0-GetTimer) | Retrieves complete details about a timer including its timing, response text, flags, and script. |
| [GetTimerInfo](Lua-API-0.3.0-GetTimerInfo) | Gets specific information about a timer using numeric info type codes. |
| [GetTimerList](Lua-API-0.3.0-GetTimerList) | Returns an array of all timer names defined in the current world. |
| [GetTimerOption](Lua-API-0.3.0-GetTimerOption) | Gets a timer option value using named option strings. |
| [IsTimer](Lua-API-0.3.0-IsTimer) | Checks whether a timer with the given name exists in the current world. |
| [ResetTimer](Lua-API-0.3.0-ResetTimer) | Resets a timer to fire again from the current time. |
| [ResetTimers](Lua-API-0.3.0-ResetTimers) | Resets all timers in the current world to fire again from the current time. |
| [SetTimerOption](Lua-API-0.3.0-SetTimerOption) | Sets a timer option value using named option strings. |

---

[[Back to API Index|Lua-API-0.3.0]]