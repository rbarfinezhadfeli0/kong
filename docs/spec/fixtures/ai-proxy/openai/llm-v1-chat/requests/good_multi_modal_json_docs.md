# Documentation: good_multi_modal.json

## File Metadata

- **Path**: `spec/fixtures/ai-proxy/openai/llm-v1-chat/requests/good_multi_modal.json`
- **Size**: 472 bytes
- **Lines**: 24
- **Type**: text

## Original Source

```json
{
	"messages": [
		{
			"role": "system",
			"content": "You are a helpful assistant."
		},
		{
			"role": "user",
			"content": [
				{
					"type": "text",
					"text": "What's in this image?"
				},
				{
					"type": "image_url",
					"image_url": {
						"url": "https://upload.wikimedia.org/wikipedia/commons/thumb/d/dd/Gfp-wisconsin-madison-the-nature-boardwalk.jpg/2560px-Gfp-wisconsin-madison-the-nature-boardwalk.jpg"
					}
				}
			]
		}
	],
	"stream": false
}
```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:53.493407Z

---
*Auto-generated documentation*
