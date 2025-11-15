# Documentation: expression_http_headers_sensitive.yml

## File Metadata

- **Path**: `changelog/3.6.0/kong/expression_http_headers_sensitive.yml`
- **Size**: 270 bytes
- **Lines**: 7
- **Type**: text

## Original Source

```yaml
message: |
    Header value matching (`http.headers.*`) in `expressions` router flavor are now case sensitive.
    This change does not affect on `traditional_compatible` mode
    where header value match are always performed ignoring the case.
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

- Generated: 2025-11-15T12:43:33.536472Z

---
*Auto-generated documentation*
