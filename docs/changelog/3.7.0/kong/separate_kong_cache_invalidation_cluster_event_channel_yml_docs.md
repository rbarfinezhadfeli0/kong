# Documentation: separate_kong_cache_invalidation_cluster_event_channel.yml

## File Metadata

- **Path**: `changelog/3.7.0/kong/separate_kong_cache_invalidation_cluster_event_channel.yml`
- **Size**: 214 bytes
- **Lines**: 5
- **Type**: text

## Original Source

```yaml
message: |
  Each Kong cache instance now utilizes its own cluster event channel. This approach isolates cache invalidation events and reducing the generation of unnecessary worker events.
type: bugfix
scope: Core

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:34.705880Z

---
*Auto-generated documentation*
