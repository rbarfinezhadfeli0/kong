# Documentation: feat-queue-concurrency-limit.yml

## File Metadata

- **Path**: `changelog/3.8.0/kong/feat-queue-concurrency-limit.yml`
- **Size**: 301 bytes
- **Lines**: 6
- **Type**: text

## Original Source

```yaml
message: |
  Added a new configuration `concurrency_limit`(integer, default to 1) for Queue to specify the number of delivery timers.
  Note that setting `concurrency_limit` to `-1` means no limit at all, and each HTTP log entry would create an individual timer for sending.
type: feature
scope: Core

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:35.850609Z

---
*Auto-generated documentation*
