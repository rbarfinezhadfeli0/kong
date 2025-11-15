# Documentation: fix_api_405_vaults_validate_endpoint.yml

## File Metadata

- **Path**: `changelog/3.7.0/kong/fix_api_405_vaults_validate_endpoint.yml`
- **Size**: 246 bytes
- **Lines**: 4
- **Type**: text

## Original Source

```yaml
message: "**Admin API**: fixed an issue where calling the endpoint `POST /schemas/vaults/validate` was conflicting with the endpoint `/schemas/vaults/:name` which only has GET implemented, hence resulting in a 405."
type: bugfix
scope: Admin API

```

## Overview

API implementation file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:34.696477Z

---
*Auto-generated documentation*
