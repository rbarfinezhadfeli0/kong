# Documentation: decrease-cocurrency-limit-of-timer-ng.yml

## File Metadata

- **Path**: `changelog/3.7.0/kong/decrease-cocurrency-limit-of-timer-ng.yml`
- **Size**: 315 bytes
- **Lines**: 4
- **Type**: text

## Original Source

```yaml
message: |
    Fixed a bug where, if the the ulimit setting (open files) was low, Kong would fail to start as the `lua-resty-timer-ng` exhausted the available `worker_connections`. Decreased the concurrency range of the `lua-resty-timer-ng` library from `[512, 2048]` to `[256, 1024]` to fix this bug.
type: bugfix

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:34.674022Z

---
*Auto-generated documentation*
