# Documentation: 005_320_to_330_spec.lua

## File Metadata

- **Path**: `spec/05-migration/plugins/rate-limiting/migrations/005_320_to_330_spec.lua`
- **Size**: 286 bytes
- **Lines**: 10
- **Type**: text

## Original Source

```lua
local uh = require "spec/upgrade_helpers"

describe("database migration", function ()
  if uh.database_type() == "postgres" then
    uh.all_phases("has created the expected triggers", function ()
      assert.database_has_trigger("ratelimiting_metrics_ttl_trigger")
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

- Generated: 2025-11-15T12:43:53.399574Z

---
*Auto-generated documentation*
