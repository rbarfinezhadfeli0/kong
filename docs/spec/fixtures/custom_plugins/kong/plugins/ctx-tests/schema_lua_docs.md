# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/ctx-tests/schema.lua`
- **Size**: 661 bytes
- **Lines**: 28
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


-- TODO: At the moment this tests the happy case. Perhaps it could be extended to work
--      even with unhappy cases, e.g. together with error-generator plugin. Or the plugin
--      could be made to error by itself.
return {
  name = "ctx-tests",
  fields = {
    {
      protocols = typedefs.protocols { default = { "http", "https", "tcp", "tls", "grpc", "grpcs" } },
    },
    {
      config = {
        type = "record",
        fields = {
          {
            buffered = {
              type = "boolean",
              default = false,
            },
          },
        },
      },
    },
  },
}

```

## Overview

Test file containing test cases.

## Components

*No major components*

## Dependencies

- `kong.db.schema.typedefs`

## Notes

- Generated: 2025-11-15T12:43:56.028968Z

---
*Auto-generated documentation*
