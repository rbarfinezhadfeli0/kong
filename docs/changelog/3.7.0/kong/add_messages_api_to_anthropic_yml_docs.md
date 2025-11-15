# Documentation: add-messages-api-to-anthropic.yml

## File Metadata

- **Path**: `changelog/3.7.0/kong/add-messages-api-to-anthropic.yml`
- **Size**: 254 bytes
- **Lines**: 7
- **Type**: text

## Original Source

```yaml
"message": |
  **AI Proxy**: To support the new messages API of `Anthropic`, the upstream path of the `Anthropic` for `llm/v1/chat` route type has changed from `/v1/complete` to `/v1/messages`.
"type": breaking_change
"scope": Plugin
"jiras":
- FTI-5770

```

## Overview

API implementation file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:34.659048Z

---
*Auto-generated documentation*
