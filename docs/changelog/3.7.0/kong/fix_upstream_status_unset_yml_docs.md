# Documentation: fix-upstream-status-unset.yml

## File Metadata

- **Path**: `changelog/3.7.0/kong/fix-upstream-status-unset.yml`
- **Size**: 250 bytes
- **Lines**: 4
- **Type**: text

## Original Source

```yaml
message: Fixed a bug that `X-Kong-Upstream-Status` didn't appear in the response headers even if it was set in the `headers` parameter in the `kong.conf` file when the response was hit and returned by the Proxy Cache plugin.
scope: Core
type: bugfix

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:34.693482Z

---
*Auto-generated documentation*
