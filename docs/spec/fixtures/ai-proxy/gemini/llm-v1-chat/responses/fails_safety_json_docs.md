# Documentation: fails_safety.json

## File Metadata

- **Path**: `spec/fixtures/ai-proxy/gemini/llm-v1-chat/responses/fails_safety.json`
- **Size**: 649 bytes
- **Lines**: 31
- **Type**: text

## Original Source

```json
{
  "candidates": [
    {
      "finishReason": "SAFETY",
      "index": 0,
      "safetyRatings": [
        {
          "category": "HARM_CATEGORY_SEXUALLY_EXPLICIT",
          "probability": "NEGLIGIBLE"
        },
        {
          "category": "HARM_CATEGORY_HATE_SPEECH",
          "probability": "NEGLIGIBLE"
        },
        {
          "category": "HARM_CATEGORY_HARASSMENT",
          "probability": "NEGLIGIBLE"
        },
        {
          "category": "HARM_CATEGORY_DANGEROUS_CONTENT",
          "probability": "MEDIUM"
        }
      ]
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 319,
    "totalTokenCount": 319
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

- Generated: 2025-11-15T12:43:53.453291Z

---
*Auto-generated documentation*
