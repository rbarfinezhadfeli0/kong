# Documentation: llm-v1-chat.json

## File Metadata

- **Path**: `spec/fixtures/ai-proxy/unit/expected-requests/gemini/llm-v1-chat.json`
- **Size**: 1087 bytes
- **Lines**: 57
- **Type**: text

## Original Source

```json
{
  "contents": [
    {
      "role": "user",
      "parts": [
        {
          "text": "What is 1 + 2?"
        }
      ]
    },
    {
      "role": "model",
      "parts": [
        {
          "text": "The sum of 1 + 2 is 3. If you have any more math questions or if there's anything else I can help you with, feel free to ask!"
        }
      ]
    },
    {
      "role": "user",
      "parts": [
        {
          "text": "Multiply that by 2"
        }
      ]
    },
    {
      "role": "model",
      "parts": [
        {
          "text": "Certainly! If you multiply 3 by 2, the result is 6. If you have any more questions or if there's anything else I can help you with, feel free to ask!"
        }
      ]
    },
    {
      "role": "user",
      "parts": [
        {
          "text": "Why can't you divide by zero?"
        }
      ]
    }
  ],
  "generationConfig": {
    "temperature": 0.8,
    "topK": 1,
    "topP": 0.6,
    "maxOutputTokens": 8192
  },
  "systemInstruction": {
    "parts": [
      {
        "text": "You are a mathematician."
      }
    ]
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

- Generated: 2025-11-15T12:43:54.615038Z

---
*Auto-generated documentation*
