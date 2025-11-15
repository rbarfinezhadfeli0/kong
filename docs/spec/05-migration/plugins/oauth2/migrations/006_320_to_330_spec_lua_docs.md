# Documentation: 006_320_to_330_spec.lua

## File Metadata

- **Path**: `spec/05-migration/plugins/oauth2/migrations/006_320_to_330_spec.lua`
- **Size**: 355 bytes
- **Lines**: 11
- **Type**: text

## Original Source

```lua
local uh = require "spec/upgrade_helpers"

describe("database migration", function ()
  if uh.database_type() == "postgres" then
    uh.all_phases("has created the expected triggers", function ()
      assert.database_has_trigger("oauth2_authorization_codes_ttl_trigger")
      assert.database_has_trigger("oauth2_tokens_ttl_trigger")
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

- Generated: 2025-11-15T12:43:53.392408Z

---
*Auto-generated documentation*
