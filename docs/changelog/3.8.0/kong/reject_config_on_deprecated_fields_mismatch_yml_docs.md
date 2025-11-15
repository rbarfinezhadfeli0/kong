# Documentation: reject-config-on-deprecated-fields-mismatch.yml

## File Metadata

- **Path**: `changelog/3.8.0/kong/reject-config-on-deprecated-fields-mismatch.yml`
- **Size**: 224 bytes
- **Lines**: 6
- **Type**: text

## Original Source

```yaml
message: |
  Changed the behaviour of shorthand fields that are used to describe deprecated fields. If
  both fields are sent in the request and their values mismatch - the request will be rejected.
type: bugfix
scope: Core

```

## Overview

Configuration file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:36.989168Z

---
*Auto-generated documentation*
