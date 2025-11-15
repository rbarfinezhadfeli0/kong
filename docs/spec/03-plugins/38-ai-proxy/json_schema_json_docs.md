# Documentation: json-schema.json

## File Metadata

- **Path**: `spec/03-plugins/38-ai-proxy/json-schema.json`
- **Size**: 1240 bytes
- **Lines**: 65
- **Type**: text

## Original Source

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "oneOf": [
    {
      "$ref": "#/definitions/llm-v1-completions"
    },
    {
      "$ref": "#/definitions/llm-v1-chat"
    }
  ],
  "definitions": {
    "llm-v1-completions": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "prompt": {
          "type": "string"
        },
        "id": {
          "type": "string"
        }
      },
      "required": [
        "prompt"
      ],
      "title": "llm-v1-completions"
    },
    "llm-v1-chat": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "messages": {
          "type": "array",
          "items": {
            "$ref": "#/definitions/message"
          }
        },
        "id": {
          "type": "string"
        }
      },
      "required": [
        "messages"
      ],
      "title": "llm-v1-chat"
    },
    "message": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "role": {
          "type": "string"
        },
        "content": {
          "type": "string"
        }
      },
      "required": [
        "content",
        "role"
      ],
      "title": "message"
    }
  }
}
```

## Overview

Schema definition file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:52.206899Z

---
*Auto-generated documentation*
