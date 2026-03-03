# Network Functions

Functions for sending data to the MUD server.

**7 functions**

| Function | Description |
|----------|-------------|
| [Connect](Lua-API-0.0.0-dev-Connect) | Initiates a connection to the MUD server using the world's configured host and port. |
| [Disconnect](Lua-API-0.0.0-dev-Disconnect) | Disconnects from the MUD server. |
| [Send](Lua-API-0.0.0-dev-Send) | Sends text to the MUD as if typed by the user. |
| [SendImmediate](Lua-API-0.0.0-dev-SendImmediate) | Sends text to the MUD immediately, bypassing the command queue. |
| [SendNoEcho](Lua-API-0.0.0-dev-SendNoEcho) | Sends text to the MUD silently - no echo to output, no queueing, and no logging. |
| [SendPush](Lua-API-0.0.0-dev-SendPush) | Sends text to the MUD and adds it to the command history for later recall. |
| [SendSpecial](Lua-API-0.0.0-dev-SendSpecial) | Sends text to the MUD with full control over all send options. |

---

[[Back to API Index|Lua-API-0.0.0-dev]]