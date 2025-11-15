# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/invalidations/handler.lua`
- **Size**: 527 bytes
- **Lines**: 31
- **Type**: text

## Original Source

```lua
local kong = kong
local assert = assert


local counts = {}


local Invalidations = {
  PRIORITY = 0,
  VERSION = "1.0",
}


function Invalidations:init_worker()
  assert(kong.cluster_events:subscribe("invalidations", function(key)
    counts[key] = (counts[key] or 0) + 1
  end))

  assert(kong.cluster_events:subscribe("invalidations_kong_core_db_cache", function(key)
    counts[key] = (counts[key] or 0) + 1
  end))
end


function Invalidations:access(_)
  return kong.response.exit(200, counts)
end


return Invalidations

```

## Overview

Source code file.

## Components

- 4 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.066748Z

---
*Auto-generated documentation*
