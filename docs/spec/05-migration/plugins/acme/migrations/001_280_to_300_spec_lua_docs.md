# Documentation: 001_280_to_300_spec.lua

## File Metadata

- **Path**: `spec/05-migration/plugins/acme/migrations/001_280_to_300_spec.lua`
- **Size**: 518 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```lua
local uh = require "spec/upgrade_helpers"

if uh.database_type() == 'postgres' then
  describe("acme database migration", function()
      uh.old_after_up("has created the index", function()
          local db = uh.get_database()
          local res, err = db.connector:query([[
            SELECT *
            FROM pg_stat_all_indexes
            WHERE relname = 'acme_storage' AND indexrelname = 'acme_storage_ttl_idx'
          ]])
          assert.falsy(err)
          assert.equal(1, #res)
      end)
  end)
end

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `spec/upgrade_helpers`

## Notes

- Generated: 2025-11-15T12:43:52.274164Z

---
*Auto-generated documentation*
