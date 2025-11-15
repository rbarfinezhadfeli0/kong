# Documentation: tool_choice_required.json

## File Metadata

- **Path**: `spec/fixtures/ai-proxy/openai/llm-v1-chat/requests/tool_choice_required.json`
- **Size**: 354 bytes
- **Lines**: 22
- **Type**: text

## Original Source

```json
{
  "model": "gpt-4-0613",
  "messages": [
    {
      "role": "user",
      "content": "What is the weather today in Paris?"
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_current_weather",
        "parameters": {
          "location": "Paris"
        }
      }
    }
  ],
  "tool_choice": "required"
}

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:53.497868Z

---
*Auto-generated documentation*
