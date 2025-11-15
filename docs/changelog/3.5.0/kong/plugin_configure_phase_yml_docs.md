# Documentation: plugin-configure-phase.yml

## File Metadata

- **Path**: `changelog/3.5.0/kong/plugin-configure-phase.yml`
- **Size**: 304 bytes
- **Lines**: 7
- **Type**: text

## Original Source

```yaml
message: >
  Plugins can now implement `Plugin:configure(configs)` function that is called whenever
  there is a change in plugin entities. An array of current plugin configurations is
  passed to the function, or `nil` in case there is no active configurations for the plugin.
type: feature
scope: Core

```

## Overview

Configuration file.

## Components

- 2 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:33.493307Z

---
*Auto-generated documentation*
