# Documentation: fix-for-null-aware-shorthand.yml

## File Metadata

- **Path**: `changelog/3.8.0/kong/fix-for-null-aware-shorthand.yml`
- **Size**: 224 bytes
- **Lines**: 6
- **Type**: text

## Original Source

```yaml
message: |
  Changed the way deprecated shorthand fields are used with new fields.
  If the new field contains null it allows for deprecated field to overwrite it if both are present in the request.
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

- Generated: 2025-11-15T12:43:35.868107Z

---
*Auto-generated documentation*
