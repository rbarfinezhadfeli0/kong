# Documentation: response-in-json.json

## File Metadata

- **Path**: `spec/fixtures/ai-proxy/gemini/request-transformer/response-in-json.json`
- **Size**: 610 bytes
- **Lines**: 23
- **Type**: text

## Original Source

```json
{
    "candidates": [
      {
        "content": {
          "role": "model",
          "parts": [
            {
              "text": " {\n    \"persons\": [\n      {\n        \"name\": \"Kong A\",\n        \"age\": 62\n      },\n      {\n        \"name\": \"Kong B\",\n        \"age\": 84\n      }\n    ]\n  }\n"
            }
          ]
        },
        "finishReason": "STOP",
        "avgLogprobs": -0.013348851691592823
      }
    ],
    "usageMetadata": {
      "promptTokenCount": 2,
      "candidatesTokenCount": 11,
      "totalTokenCount": 13
    },
    "modelVersion": "gemini-1.5-flash-002"
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:53.455669Z

---
*Auto-generated documentation*
