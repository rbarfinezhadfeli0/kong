# Documentation: feat-via.yml

## File Metadata

- **Path**: `changelog/3.8.0/kong/feat-via.yml`
- **Size**: 267 bytes
- **Lines**: 7
- **Type**: text

## Original Source

```yaml
message: |
  Append gateway info to upstream `Via` header like `1.1 kong/3.8.0`, and optionally to
  response `Via` header if it is present in the `headers` config of "kong.conf", like `2 kong/3.8.0`,
  according to `RFC7230` and `RFC9110`.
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

- Generated: 2025-11-15T12:43:35.852406Z

---
*Auto-generated documentation*
