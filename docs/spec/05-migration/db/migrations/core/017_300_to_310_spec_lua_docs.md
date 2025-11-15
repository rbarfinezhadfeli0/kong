# Documentation: 017_300_to_310_spec.lua

## File Metadata

- **Path**: `spec/05-migration/db/migrations/core/017_300_to_310_spec.lua`
- **Size**: 242 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```lua
local uh = require "spec/upgrade_helpers"

describe("database migration", function()
    uh.old_after_up("has created the expected new columns", function()
        assert.table_has_column("upstreams", "use_srv_name", "boolean")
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

- Generated: 2025-11-15T12:43:52.265117Z

---
*Auto-generated documentation*
