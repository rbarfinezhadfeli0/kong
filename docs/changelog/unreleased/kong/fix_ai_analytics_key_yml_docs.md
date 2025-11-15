# Documentation: fix-ai-analytics-key.yml

## File Metadata

- **Path**: `changelog/unreleased/kong/fix-ai-analytics-key.yml`
- **Size**: 386 bytes
- **Lines**: 7
- **Type**: text

## Original Source

```yaml
message: |
   **AI Plugins**: Changed the serialized log key of AI metrics from `ai.ai-proxy` to `ai.proxy`, to avoid conflicts with metrics
   generated from plugins other than AI Proxy and AI Proxy Advanced. Users using logging plugins like file-log, http-log, etc. would
   except to update metrics pipeline configurations to reflect this change.
type: breaking_change
scope: Plugin

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `plugins`

## Notes

- Generated: 2025-11-15T12:43:38.161481Z

---
*Auto-generated documentation*
