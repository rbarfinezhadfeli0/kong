# Documentation: handler.lua

## File Metadata

- **Path**: `kong/plugins/ai-prompt-template/handler.lua`
- **Size**: 315 bytes
- **Lines**: 11
- **Type**: text

## Original Source

```lua

local ai_plugin_base = require("kong.llm.plugin.base")

local NAME = "ai-prompt-template"
local PRIORITY = 773

local AIPlugin = ai_plugin_base.define(NAME, PRIORITY)

AIPlugin:enable(AIPlugin.register_filter(require("kong.plugins." .. NAME .. ".filters.render-prompt-template")))

return AIPlugin:as_kong_plugin()
```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:41.987778Z

---
*Auto-generated documentation*
