# Documentation: pluginsocket-proto-wrong-type.yml

## File Metadata

- **Path**: `changelog/3.7.0/kong/pluginsocket-proto-wrong-type.yml`
- **Size**: 228 bytes
- **Lines**: 4
- **Type**: text

## Original Source

```yaml
message: |
  Fix an issue where external plugins using the protobuf-based protocol would fail to call the `kong.Service.SetUpstream` method with an error `bad argument #2 to 'encode' (table expected, got boolean)`.
type: bugfix

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:34.703920Z

---
*Auto-generated documentation*
