# Documentation: 000_base.lua

## File Metadata

- **Path**: `spec/fixtures/migrations/kong/db/migrations/core/000_base.lua`
- **Size**: 562 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```lua
return {
  postgres = {
    up = [[
      CREATE TABLE IF NOT EXISTS "cluster_events" (
        "id"         UUID                       PRIMARY KEY,
        "node_id"    UUID                       NOT NULL,
        "at"         TIMESTAMP WITH TIME ZONE   NOT NULL,
        "nbf"        TIMESTAMP WITH TIME ZONE,
        "expire_at"  TIMESTAMP WITH TIME ZONE   NOT NULL,
        "channel"    TEXT,
        "data"       TEXT
      );
      CREATE TABLE IF NOT EXISTS "consumers" (
        "id"         UUID                       PRIMARY KEY
      );
    ]]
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

- Generated: 2025-11-15T12:43:57.373040Z

---
*Auto-generated documentation*
