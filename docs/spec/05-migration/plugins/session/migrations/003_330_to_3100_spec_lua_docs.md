# Documentation: 003_330_to_3100_spec.lua

## File Metadata

- **Path**: `spec/05-migration/plugins/session/migrations/003_330_to_3100_spec.lua`
- **Size**: 731 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```lua
local uh = require "spec/upgrade_helpers"

describe("database migration", function()
  if uh.database_type() == "postgres" then
    uh.all_phases("has created the \"session_metadatas\" table", function()
      assert.database_has_relation("session_metadatas")
      assert.table_has_column("session_metadatas", "id", "uuid")
      assert.table_has_column("session_metadatas", "session_id", "uuid")
      assert.table_has_column("session_metadatas", "sid", "text")
      assert.table_has_column("session_metadatas", "subject", "text")
      assert.table_has_column("session_metadatas", "audience", "text")
      assert.table_has_column("session_metadatas", "created_at", "timestamp with time zone", "timestamp")
    end)
  end
end)

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `spec/upgrade_helpers`

## Notes

- Generated: 2025-11-15T12:43:53.404774Z

---
*Auto-generated documentation*
