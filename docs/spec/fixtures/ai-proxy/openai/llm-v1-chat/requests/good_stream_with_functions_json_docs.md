# Documentation: good-stream-with-functions.json

## File Metadata

- **Path**: `spec/fixtures/ai-proxy/openai/llm-v1-chat/requests/good-stream-with-functions.json`
- **Size**: 1066 bytes
- **Lines**: 57
- **Type**: text

## Original Source

```json
{
  "messages": [
    {
      "content": "What is 2 + 12? Then, multiply that result by 10?",
      "role": "user"
    }
  ],
  "n": 1,
  "stream": true,
  "temperature": 0.7,
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "add",
        "description": "Adds a and b.",
        "parameters": {
          "properties": {
            "a": {
              "type": "integer"
            },
            "b": {
              "type": "integer"
            }
          },
          "required": [
            "a",
            "b"
          ],
          "type": "object"
        }
      }
    },
    {
      "type": "function",
      "function": {
        "name": "multiply",
        "description": "Multiplies a and b.",
        "parameters": {
          "properties": {
            "a": {
              "type": "integer"
            },
            "b": {
              "type": "integer"
            }
          },
          "required": [
            "a",
            "b"
          ],
          "type": "object"
        }
      }
    }
  ]
}
```

## Overview

Source code file.

## Components

- 4 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:53.490622Z

---
*Auto-generated documentation*
