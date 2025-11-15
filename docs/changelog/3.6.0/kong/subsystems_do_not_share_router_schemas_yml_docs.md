# Documentation: subsystems_do_not_share_router_schemas.yml

## File Metadata

- **Path**: `changelog/3.6.0/kong/subsystems_do_not_share_router_schemas.yml`
- **Size**: 303 bytes
- **Lines**: 7
- **Type**: text

## Original Source

```yaml
message: |
  Expressions route in `http` and `stream` subsystem now have stricter validation.
  Previously they share the same validation schema which means admin can configure expressions
  route using fields like `http.path` even for stream routes. This is no longer allowed.
type: bugfix
scope: Core

```

## Overview

Schema definition file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:34.645973Z

---
*Auto-generated documentation*
