# Documentation: llm-v1-chat.json

## File Metadata

- **Path**: `spec/fixtures/ai-proxy/unit/expected-requests/bedrock/llm-v1-chat.json`
- **Size**: 1390 bytes
- **Lines**: 55
- **Type**: text

## Original Source

```json
{
    "system": [
        {
            "text": "You are a mathematician."
        }
    ],
    "messages": [
        {
            "content": [
                {
                    "text": "What is 1 + 2?"
                }
            ],
            "role": "user"
        },
        {
            "content": [
                {
                    "text": "The sum of 1 + 2 is 3. If you have any more math questions or if there's anything else I can help you with, feel free to ask!"
                }
            ],
            "role": "assistant"
        },
        {
            "content": [
                {
                    "text": "Multiply that by 2"
                }
            ],
            "role": "user"
        },
        {
            "content": [
                {
                    "text": "Certainly! If you multiply 3 by 2, the result is 6. If you have any more questions or if there's anything else I can help you with, feel free to ask!"
                }
            ],
            "role": "assistant"
        },
        {
            "content": [
                {
                    "text": "Why can't you divide by zero?"
                }
            ],
            "role": "user"
        }
    ],
    "inferenceConfig": {
        "maxTokens": 8192,
        "temperature": 0.8,
        "topP": 0.6
    },
    "anthropic_version": "bedrock-2023-05-31"
}
```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:54.612290Z

---
*Auto-generated documentation*
