# Documentation: fix-core-pass-ctx-to-log-init-worker-errors.yml

## File Metadata

- **Path**: `changelog/3.9.0/kong/fix-core-pass-ctx-to-log-init-worker-errors.yml`
- **Size**: 131 bytes
- **Lines**: 5
- **Type**: text

## Original Source

```yaml
message: |
   Fix to always pass `ngx.ctx` to `log_init_worker_errors` as otherwise it may runtime crash.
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

- Generated: 2025-11-15T12:43:37.027830Z

---
*Auto-generated documentation*
