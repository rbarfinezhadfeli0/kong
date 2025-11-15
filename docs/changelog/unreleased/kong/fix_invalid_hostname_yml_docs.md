# Documentation: fix-invalid-hostname.yml

## File Metadata

- **Path**: `changelog/unreleased/kong/fix-invalid-hostname.yml`
- **Size**: 185 bytes
- **Lines**: 6
- **Type**: text

## Original Source

```yaml
message: >
  Fixed an issue where upstream connection pooling failed when pool names exceeded 32 characters 
  by applying a patch from upstream OpenResty.
type: "bugfix"
scope: "Core"

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `upstream`

## Notes

- Generated: 2025-11-15T12:43:38.177992Z

---
*Auto-generated documentation*
