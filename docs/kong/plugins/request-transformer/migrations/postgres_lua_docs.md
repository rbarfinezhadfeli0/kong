# Documentation: postgres.lua

## File Metadata

- **Path**: `kong/plugins/request-transformer/migrations/postgres.lua`
- **Size**: 222 bytes
- **Lines**: 11
- **Type**: text

## Original Source

```lua
local common = require "kong.plugins.request-transformer.migrations.common"


return {
  {
    name = "2017-11-28-120000_request-transformer-advanced-rename",
    up   = common.rt_rename,
    down = function() end,
  },
}

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.plugins.request-transformer.migrations.common`

## Notes

- Generated: 2025-11-15T12:43:44.396127Z

---
*Auto-generated documentation*
