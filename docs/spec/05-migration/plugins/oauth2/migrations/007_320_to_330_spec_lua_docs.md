# Documentation: 007_320_to_330_spec.lua

## File Metadata

- **Path**: `spec/05-migration/plugins/oauth2/migrations/007_320_to_330_spec.lua`
- **Size**: 239 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```lua
local uh = require "spec/upgrade_helpers"

describe("database migration", function ()
  uh.all_phases("has added the plugin_id column", function ()
    assert.table_has_column("oauth2_authorization_codes", "plugin_id", "uuid")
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

- Generated: 2025-11-15T12:43:53.393446Z

---
*Auto-generated documentation*
