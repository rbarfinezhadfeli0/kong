# Documentation: session_do_not_read_body_by_default.yml

## File Metadata

- **Path**: `changelog/3.5.0/kong/session_do_not_read_body_by_default.yml`
- **Size**: 426 bytes
- **Lines**: 9
- **Type**: text

## Original Source

```yaml
message: >
  **Session**: a new configuration field `read_body_for_logout` was added with a default value of `false`,
  that changes behavior of `logout_post_arg` in a way that it is not anymore considered if the
  `read_body_for_logout` is not explicitly set to `true`. This is to avoid session plugin from reading
  request bodies by default on e.g. `POST` request for logout detection.

type: breaking_change
scope: Plugin

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `reading`

## Notes

- Generated: 2025-11-15T12:43:33.495631Z

---
*Auto-generated documentation*
