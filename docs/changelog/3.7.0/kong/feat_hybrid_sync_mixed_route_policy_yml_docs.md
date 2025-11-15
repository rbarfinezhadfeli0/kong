# Documentation: feat-hybrid-sync-mixed-route-policy.yml

## File Metadata

- **Path**: `changelog/3.7.0/kong/feat-hybrid-sync-mixed-route-policy.yml`
- **Size**: 499 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```yaml
message: |
  Improved config handling when the CP runs with the router set to the `expressions` flavor:
    - If mixed config is detected and a lower DP is attached to the CP, no config will be sent at all
    - If the expression is invalid on the CP, no config will be sent at all
    - If the expression is invalid on a lower DP, it will be sent to the DP and DP validation will catch this and communicate back to the CP (this could result in partial config application)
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

- Generated: 2025-11-15T12:43:34.676869Z

---
*Auto-generated documentation*
