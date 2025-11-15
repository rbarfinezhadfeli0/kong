# Documentation: fix-cli-db-timeout-overrides.yml

## File Metadata

- **Path**: `changelog/3.7.0/kong/fix-cli-db-timeout-overrides.yml`
- **Size**: 176 bytes
- **Lines**: 6
- **Type**: text

## Original Source

```yaml
message: |
  Fixed an issue where the `pg_timeout` was overridden to `60s` even if `--db-timeout`
  was not explicitly passed in CLI arguments.
type: bugfix
scope: CLI Command

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:34.682066Z

---
*Auto-generated documentation*
