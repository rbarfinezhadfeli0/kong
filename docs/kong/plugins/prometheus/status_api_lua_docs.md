# Documentation: status_api.lua

## File Metadata

- **Path**: `kong/plugins/prometheus/status_api.lua`
- **Size**: 156 bytes
- **Lines**: 11
- **Type**: text

## Original Source

```lua
local prometheus = require "kong.plugins.prometheus.exporter"


return {
  ["/metrics"] = {
    GET = function()
      prometheus.collect()
    end,
  },
}

```

## Overview

API implementation file.

## Components

- 1 function(s)

## Dependencies

- `kong.plugins.prometheus.exporter`

## Notes

- Generated: 2025-11-15T12:43:44.360732Z

---
*Auto-generated documentation*
