# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/reference-ca-cert/schema.lua`
- **Size**: 365 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```lua
return {
  name = "reference-ca-cert",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { pre_key = { type = "string", }, },
          { ca_certificates = { type = "array", required = true, elements = { type = "string", uuid = true, }, }, },
          { post_key = { type = "string", }, },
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

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.102854Z

---
*Auto-generated documentation*
