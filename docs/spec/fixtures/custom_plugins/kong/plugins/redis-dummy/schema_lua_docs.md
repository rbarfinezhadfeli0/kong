# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/redis-dummy/schema.lua`
- **Size**: 253 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```lua
local redis_schema = require "kong.tools.redis.schema"

return {
  name = "redis-dummy",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { redis = redis_schema.config_schema },
        },
      },
    },
  },
}

```

## Overview

Schema definition file.

## Components

*No major components*

## Dependencies

- `kong.tools.redis.schema`

## Notes

- Generated: 2025-11-15T12:43:56.100580Z

---
*Auto-generated documentation*
