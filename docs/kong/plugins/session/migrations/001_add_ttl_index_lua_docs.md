# Documentation: 001_add_ttl_index.lua

## File Metadata

- **Path**: `kong/plugins/session/migrations/001_add_ttl_index.lua`
- **Size**: 120 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```lua
return {
  postgres = {
    up = [[
      CREATE INDEX IF NOT EXISTS sessions_ttl_idx ON sessions (ttl);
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

- Generated: 2025-11-15T12:43:44.421654Z

---
*Auto-generated documentation*
