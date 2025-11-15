# Documentation: handler.lua

## File Metadata

- **Path**: `kong/plugins/ldap-auth/handler.lua`
- **Size**: 265 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```lua
local access = require "kong.plugins.ldap-auth.access"
local kong_meta = require "kong.meta"


local LdapAuthHandler = {
  VERSION = kong_meta.version,
  PRIORITY = 1200,
}


function LdapAuthHandler:access(conf)
  access.execute(conf)
end


return LdapAuthHandler

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.plugins.ldap-auth.access`
- `kong.meta`

## Notes

- Generated: 2025-11-15T12:43:43.206343Z

---
*Auto-generated documentation*
