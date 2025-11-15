# Documentation: fix-ctx-host-port.yml

## File Metadata

- **Path**: `changelog/3.7.0/kong/fix-ctx-host-port.yml`
- **Size**: 194 bytes
- **Lines**: 6
- **Type**: text

## Original Source

```yaml
message: |
  **PDK:** Fixed `kong.request.get_forwarded_port` to always return a number,
  which was caused by an incorrectly stored string value in `ngx.ctx.host_port`.
type: bugfix
scope: PDK

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:34.682627Z

---
*Auto-generated documentation*
