# Documentation: schema.lua

## File Metadata

- **Path**: `kong/tools/sandbox/require/schema.lua`
- **Size**: 192 bytes
- **Lines**: 6
- **Type**: text

## Original Source

```lua
return require("kong.tools.sandbox.require.lua") .. [[
kong.db.schema.typedefs kong.tools.redis.schema

kong.enterprise_edition.tools.redis.v2 kong.enterprise_edition.tools.redis.v2.schema
]]

```

## Overview

Schema definition file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:45.727351Z

---
*Auto-generated documentation*
