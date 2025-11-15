# Documentation: 018_310_to_320_spec.lua

## File Metadata

- **Path**: `spec/05-migration/db/migrations/core/018_310_to_320_spec.lua`
- **Size**: 238 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```lua
local uh = require "spec/upgrade_helpers"

describe("database migration", function()
    uh.old_after_up("has created the expected new columns", function()
        assert.table_has_column("plugins", "instance_name", "text")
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

- Generated: 2025-11-15T12:43:52.265991Z

---
*Auto-generated documentation*
