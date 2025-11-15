# Documentation: 000_base_cache_key_vs_endpoint_key.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/cache-key-vs-endpoint-key/migrations/000_base_cache_key_vs_endpoint_key.lua`
- **Size**: 683 bytes
- **Lines**: 26
- **Type**: text

## Original Source

```lua
return {
  postgres = {
    up = [[
      CREATE TABLE IF NOT EXISTS "ck_vs_ek_testcase" (
        "id"          UUID  PRIMARY KEY,
        "name"        TEXT,
        "route_id"    UUID  REFERENCES "routes" ("id") ON DELETE CASCADE,
        "service_id"  UUID  REFERENCES "services" ("id") ON DELETE CASCADE,
        "cache_key"   TEXT  UNIQUE
      );

      DO $$
      BEGIN
        CREATE UNIQUE INDEX IF NOT EXISTS "ck_vs_ek_testcase_name_idx"
          ON "ck_vs_ek_testcase" ("name");
      END$$;

      DO $$
      BEGIN
        CREATE UNIQUE INDEX IF NOT EXISTS "ck_vs_ek_testcase_cache_key_idx"
          ON "ck_vs_ek_testcase" ("cache_key");
      END$$;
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

- Generated: 2025-11-15T12:43:54.721108Z

---
*Auto-generated documentation*
