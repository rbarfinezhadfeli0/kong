# Documentation: feat-pdk-unlimited-body-size.yml

## File Metadata

- **Path**: `changelog/3.8.0/kong/feat-pdk-unlimited-body-size.yml`
- **Size**: 250 bytes
- **Lines**: 4
- **Type**: text

## Original Source

```yaml
message: Added `0` to support unlimited body size. When parameter `max_allowed_file_size` is `0`, `get_raw_body` will return the entire body, but the size of this body will still be limited by Nginx's `client_max_body_size`.
type: feature
scope: PDK

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:35.849845Z

---
*Auto-generated documentation*
