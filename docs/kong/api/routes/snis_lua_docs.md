# Documentation: snis.lua

## File Metadata

- **Path**: `kong/api/routes/snis.lua`
- **Size**: 168 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```lua
local endpoints = require "kong.api.endpoints"


return {
  -- deactivate endpoint (use /certificates/sni instead)
  ["/snis/:snis/certificate"] = endpoints.disable,
}

```

## Overview

API implementation file.

## Components

*No major components*

## Dependencies

- `kong.api.endpoints`

## Notes

- Generated: 2025-11-15T12:43:38.266135Z

---
*Auto-generated documentation*
