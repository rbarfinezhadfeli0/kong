# Documentation: tool_choice_object_function.json

## File Metadata

- **Path**: `spec/fixtures/ai-proxy/openai/llm-v1-chat/requests/tool_choice_object_function.json`
- **Size**: 439 bytes
- **Lines**: 29
- **Type**: text

## Original Source

```json
{
  "model": "gpt-4-0613",
  "messages": [
    {
      "role": "system",
      "content": "You are an AI assistant."
    },
    {
      "role": "user",
      "content": "Tell me a joke."
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "my_function",
        "parameters": {}
      }
    }
  ],
  "tool_choice": {
    "type": "function",
    "function": {
      "name": "my_function"
    }
  }
}

```

## Overview

Source code file.

## Components

- 4 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:53.496944Z

---
*Auto-generated documentation*
