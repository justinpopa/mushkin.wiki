# OpenBrowser

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.OpenBrowser(url)
```

Opens a URL in the system's default web browser.
For security, only http://, https://, and mailto: URLs are allowed.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `url` | string | URL to open |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eBadParameter (30): Invalid, empty, or disallowed URL scheme
  - eCouldNotOpenFile (30009): System failed to open URL

## Example

```lua
-- Open a website
OpenBrowser("https://www.mudconnect.com")

-- Open email client
OpenBrowser("mailto:support@example.com")

-- MXP-style link handler
function OnMXPLink(url)
    if url:match("^https?://") then
        OpenBrowser(url)
    end
end

```

## See Also

[[Execute|Lua-API-0.3.0-Execute]]

---

*Source: `world_utilities.cpp` line 890*