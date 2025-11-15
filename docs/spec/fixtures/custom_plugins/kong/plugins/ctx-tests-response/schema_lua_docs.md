# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/ctx-tests-response/schema.lua`
- **Size**: 670 bytes
- **Lines**: 28
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


-- TODO: At the moment this tests the happy case. Perhaps it could be extended to work
--      even with unhappy cases, e.g. together with error-generator plugin. Or the plugin
--      could be made to error by itself.
return {
  name = "ctx-tests-response",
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

- Generated: 2025-11-15T12:43:56.024917Z

---
*Auto-generated documentation*
