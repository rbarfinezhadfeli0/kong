# Documentation: fix-ngx-balancer-recreate-request-api-for-balancer-body-refresh.yml

## File Metadata

- **Path**: `changelog/3.9.0/kong/fix-ngx-balancer-recreate-request-api-for-balancer-body-refresh.yml`
- **Size**: 189 bytes
- **Lines**: 5
- **Type**: text

## Original Source

```yaml
message: |
  **Core**: Fixed an issue where `ngx.balancer.recreate_request` API does not refresh body buffer when `ngx.req.set_body_data` is used in balancer phase
type: bugfix
scope: Core

```

## Overview

API implementation file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:37.030328Z

---
*Auto-generated documentation*
