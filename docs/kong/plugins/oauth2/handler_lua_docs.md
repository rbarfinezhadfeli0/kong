# Documentation: handler.lua

## File Metadata

- **Path**: `kong/plugins/oauth2/handler.lua`
- **Size**: 253 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```lua
local access = require "kong.plugins.oauth2.access"
local kong_meta = require "kong.meta"


local OAuthHandler = {
  VERSION = kong_meta.version,
  PRIORITY = 1400,
}


function OAuthHandler:access(conf)
  access.execute(conf)
end


return OAuthHandler

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.plugins.oauth2.access`
- `kong.meta`

## Notes

- Generated: 2025-11-15T12:43:43.221381Z

---
*Auto-generated documentation*
