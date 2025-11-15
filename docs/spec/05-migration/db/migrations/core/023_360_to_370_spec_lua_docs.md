# Documentation: 023_360_to_370_spec.lua

## File Metadata

- **Path**: `spec/05-migration/db/migrations/core/023_360_to_370_spec.lua`
- **Size**: 623 bytes
- **Lines**: 13
- **Type**: text

## Original Source

```lua
local uh = require "spec/upgrade_helpers"

describe("database migration", function()
  uh.old_after_up("has created the \"clustering_rpc_requests\" table", function()
    assert.database_has_relation("clustering_rpc_requests")
    assert.table_has_column("clustering_rpc_requests", "id", "bigint")
    assert.table_has_column("clustering_rpc_requests", "node_id", "uuid")
    assert.table_has_column("clustering_rpc_requests", "reply_to", "uuid")
    assert.table_has_column("clustering_rpc_requests", "ttl", "timestamp with time zone")
    assert.table_has_column("clustering_rpc_requests", "payload", "json")
  end)
end)

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `spec/upgrade_helpers`

## Notes

- Generated: 2025-11-15T12:43:52.270669Z

---
*Auto-generated documentation*
