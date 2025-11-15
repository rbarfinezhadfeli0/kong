# Documentation: targets.lua

## File Metadata

- **Path**: `kong/api/routes/targets.lua`
- **Size**: 264 bytes
- **Lines**: 10
- **Type**: text

## Original Source

```lua
local endpoints = require "kong.api.endpoints"


return {
  -- deactivate endpoints (use /upstream/{upstream}/targets instead)
  ["/targets"] = endpoints.disable,
  ["/targets/:targets"] = endpoints.disable,
  ["/targets/:targets/upstream"] = endpoints.disable,
}

```

## Overview

API implementation file.

## Components

*No major components*

## Dependencies

- `kong.api.endpoints`

## Notes

- Generated: 2025-11-15T12:43:38.267764Z

---
*Auto-generated documentation*
