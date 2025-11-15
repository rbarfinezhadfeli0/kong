# Documentation: fix-filter-finalize-in-send-header-clear-context.yml

## File Metadata

- **Path**: `changelog/3.8.0/kong/fix-filter-finalize-in-send-header-clear-context.yml`
- **Size**: 238 bytes
- **Lines**: 3
- **Type**: text

## Original Source

```yaml
message: Fixed an issue where `lua-nginx-module` context was cleared when `ngx.send_header()` triggered `filter_finalize` [openresty/lua-nginx-module#2323](https://github.com/openresty/lua-nginx-module/pull/2323).
type: bugfix
scope: Core
```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:35.867400Z

---
*Auto-generated documentation*
