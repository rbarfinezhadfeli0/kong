# Documentation: 019_320_to_330_spec.lua

## File Metadata

- **Path**: `spec/05-migration/db/migrations/core/019_320_to_330_spec.lua`
- **Size**: 1340 bytes
- **Lines**: 23
- **Type**: text

## Original Source

```lua
local uh = require "spec/upgrade_helpers"

describe("database migration", function()
    uh.old_after_up("has created the expected new columns", function()
      assert.table_has_column("ca_certificates", "updated_at", "timestamp with time zone", "timestamp")
      assert.table_has_column("certificates", "updated_at", "timestamp with time zone", "timestamp")
      assert.table_has_column("consumers", "updated_at", "timestamp with time zone", "timestamp")
      assert.table_has_column("plugins", "updated_at", "timestamp with time zone", "timestamp")
      assert.table_has_column("snis", "updated_at", "timestamp with time zone", "timestamp")
      assert.table_has_column("targets", "updated_at", "timestamp with time zone", "timestamp")
      assert.table_has_column("upstreams", "updated_at", "timestamp with time zone", "timestamp")
      assert.table_has_column("workspaces", "updated_at", "timestamp with time zone", "timestamp")
      assert.table_has_column("clustering_data_planes", "updated_at", "timestamp with time zone", "timestamp")
    end)

    if uh.database_type() == "postgres" then
      uh.all_phases("has created the expected triggers", function ()
        assert.database_has_trigger("cluster_events_ttl_trigger")
        assert.database_has_trigger("clustering_data_planes_ttl_trigger")
      end)
    end
end)

```

## Overview

Source code file.

## Components

- 3 function(s)

## Dependencies

- `spec/upgrade_helpers`

## Notes

- Generated: 2025-11-15T12:43:52.266834Z

---
*Auto-generated documentation*
