# Network Functions

Functions for sending data to the MUD server.

**8 functions**

| Function | Description |
|----------|-------------|
| [Connect](Lua-API-0.3.0-Connect) | Initiates a connection to the MUD server using the world's configured host and port. |
| [Disconnect](Lua-API-0.3.0-Disconnect) | Disconnects from the MUD server. |
| [IsConnected](Lua-API-0.3.0-IsConnected) | Checks whether the client is currently connected to the MUD server. |
| [Send](Lua-API-0.3.0-Send) | Sends text to the MUD as if typed by the user. |
| [SendImmediate](Lua-API-0.3.0-SendImmediate) | Sends text to the MUD immediately, bypassing the command queue. |
| [SendNoEcho](Lua-API-0.3.0-SendNoEcho) | Sends text to the MUD silently - no echo to output, no queueing, and no logging. |
| [SendPush](Lua-API-0.3.0-SendPush) | Sends text to the MUD and adds it to the command history for later recall. |
| [SendSpecial](Lua-API-0.3.0-SendSpecial) | Sends text to the MUD with full control over all send options. |

---

[[Back to API Index|Lua-API-0.3.0]]