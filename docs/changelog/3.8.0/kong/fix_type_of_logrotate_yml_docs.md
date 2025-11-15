# Documentation: fix-type-of-logrotate.yml

## File Metadata

- **Path**: `changelog/3.8.0/kong/fix-type-of-logrotate.yml`
- **Size**: 293 bytes
- **Lines**: 6
- **Type**: text

## Original Source

```yaml
message: |
    The kong.logrotate configuration file will no longer be overwritten during upgrade.
    When upgrading, set the environment variable `DEBIAN_FRONTEND=noninteractive` on Debian/Ubuntu to avoid any interactive prompts and enable fully automatic upgrades.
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

- Generated: 2025-11-15T12:43:35.881759Z

---
*Auto-generated documentation*
