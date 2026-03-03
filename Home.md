# Mushkin

**Mushkin** is a modern MUD client built with Qt 6, designed as a cross-platform rewrite of [MUSHclient](http://www.gammon.com.au/mushclient/) with full Lua scripting API compatibility.

## Features

- **MUSHclient-compatible Lua API** - 275+ functions for scripting
- **Plugin support** - Triggers, aliases, timers, and miniwindows
- **Telnet protocols** - MCCP compression, MXP, GMCP
- **SQLite databases** - Built-in persistent storage
- **Cross-platform** - macOS and Linux (Windows planned)

## Quick Links

| Getting Started | Scripting | Reference |
|-----------------|-----------|-----------|
| [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](Lua-API-0.0.0-dev) |
| [Configuration](Configuration) | [Plugins](Plugins) | [API Versions](API-Versions) |
| [Migrating from MUSHclient](Migrating-from-MUSHclient) | [MiniWindows](MiniWindows) | [Building from Source](Building-from-Source) |

## Lua API Overview

Mushkin provides a comprehensive Lua API compatible with MUSHclient scripts:

| Category | Functions | Description |
|----------|-----------|-------------|
| [Output](Lua-API-0.0.0-dev-Output) | 36 | Display text, colors, ANSI |
| [Triggers](Lua-API-0.0.0-dev-Triggers) | 17 | Pattern matching on MUD output |
| [Aliases](Lua-API-0.0.0-dev-Aliases) | 15 | Command shortcuts and macros |
| [Timers](Lua-API-0.0.0-dev-Timers) | 21 | Scheduled and repeating tasks |
| [MiniWindows](Lua-API-0.0.0-dev-MiniWindows) | 0 | Custom graphics overlays |
| [Database](Lua-API-0.0.0-dev-Database) | 21 | SQLite storage |

[View complete API Reference →](Lua-API-0.0.0-dev)

## Getting Help

- **Issues & Bugs**: [GitHub Issues](https://github.com/justinpopa/mushkin/issues)
- **Discussions**: [GitHub Discussions](https://github.com/justinpopa/mushkin/discussions)

---

*Current API version: 0.0.0-dev*
