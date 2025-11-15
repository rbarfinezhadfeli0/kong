# Documentation: expressions_not_operator.yml

## File Metadata

- **Path**: `changelog/3.6.0/kong/expressions_not_operator.yml`
- **Size**: 209 bytes
- **Lines**: 6
- **Type**: text

## Original Source

```yaml
message: |
  The expressions route now supports the `!` (not) operator, which allows creating routes like
  `!(http.path =^ "/a")` and `!(http.path == "/a" || http.path == "/b")`
type: "feature"
scope: "Core"

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:33.537115Z

---
*Auto-generated documentation*
