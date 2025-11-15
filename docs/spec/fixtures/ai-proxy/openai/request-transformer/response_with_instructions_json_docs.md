# Documentation: response-with-instructions.json

## File Metadata

- **Path**: `spec/fixtures/ai-proxy/openai/request-transformer/response-with-instructions.json`
- **Size**: 734 bytes
- **Lines**: 23
- **Type**: text

## Original Source

```json
{
  "choices": [
      {
          "finish_reason": "stop",
          "index": 0,
          "message": {
              "content": "{\n  \"status\": 209,\n  \"headers\": {\n    \"content-type\": \"application/xml\"\n  },\n  \"body\": \"<persons>\n  <person>\n    <name>Kong A</name>\n    <age>62</age>\n  </person>\n  <person>\n    <name>Kong B</name>\n    <age>84</age>\n  </person>\n</persons>\"\n}\n",
              "role": "assistant"
          }
      }
  ],
  "created": 1701947430,
  "id": "chatcmpl-8T6YwgvjQVVnGbJ2w8hpOA17SeNy2",
  "model": "gpt-3.5-turbo-0613",
  "object": "chat.completion",
  "system_fingerprint": null,
  "usage": {
      "completion_tokens": 12,
      "prompt_tokens": 25,
      "total_tokens": 37
  }
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:54.607531Z

---
*Auto-generated documentation*
