# Documentation: 003_10_to_112.lua

## File Metadata

- **Path**: `kong/plugins/rate-limiting/migrations/003_10_to_112.lua`
- **Size**: 178 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```lua
return {
  postgres = {
    up = [[
      CREATE INDEX IF NOT EXISTS ratelimiting_metrics_idx ON ratelimiting_metrics (service_id, route_id, period_date, period);
    ]],
  },
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:44.377138Z

---
*Auto-generated documentation*
