# Documentation: dump_lmdb_key.lua

## File Metadata

- **Path**: `spec/fixtures/dump_lmdb_key.lua`
- **Size**: 88 bytes
- **Lines**: 5
- **Type**: text

## Original Source

```lua
local lmdb = require("resty.lmdb")
local key = assert(arg[1])

ngx.print(lmdb.get(key))

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:57.302070Z

---
*Auto-generated documentation*
