# Documentation: fix-pdk-clear-query-arg-space-encoding.yml

## File Metadata

- **Path**: `changelog/unreleased/kong/fix-pdk-clear-query-arg-space-encoding.yml`
- **Size**: 364 bytes
- **Lines**: 7
- **Type**: text

## Original Source

```yaml
message: |
   **kong.service.request.clear_query_arg**: Changed the encoding of spaces in query arguments from `+`
   to `%20` as a short-term solution to an issue that some users are reporting. While the `+` is correct
   encoding of space in querystrings, Kong uses `%20` in many other APIs (inherited from Nginx / OpenResty)
type: breaking_change
scope: Plugin

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `Nginx`

## Notes

- Generated: 2025-11-15T12:43:38.183359Z

---
*Auto-generated documentation*
