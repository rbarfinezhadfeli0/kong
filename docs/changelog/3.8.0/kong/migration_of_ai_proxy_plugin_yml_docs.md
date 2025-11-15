# Documentation: migration_of_ai_proxy_plugin.yml

## File Metadata

- **Path**: `changelog/3.8.0/kong/migration_of_ai_proxy_plugin.yml`
- **Size**: 378 bytes
- **Lines**: 7
- **Type**: text

## Original Source

```yaml
message: |
  **AI-proxy**: A configuration validation is added to prevent from enabling `log_statistics` upon
  providers not supporting statistics. Accordingly, the default of `log_statistics` is changed from
  `true` to `false`, and a database migration is added as well for disabling `log_statistics` if it
  has already been enabled upon unsupported providers.
type: bugfix

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `enabling`

## Notes

- Generated: 2025-11-15T12:43:35.890978Z

---
*Auto-generated documentation*
