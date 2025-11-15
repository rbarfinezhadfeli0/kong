# Documentation: reserved_words.lua

## File Metadata

- **Path**: `kong/plugins/acme/reserved_words.lua`
- **Size**: 195 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```lua
local reserved_words = {
  RENEW_KEY_PREFIX = "kong_acme:renew_config:",
  RENEW_LAST_RUN_KEY = "kong_acme:renew_last_run",
  CERTKEY_KEY_PREFIX = "kong_acme:cert_key:",
}

return reserved_words

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:41.974784Z

---
*Auto-generated documentation*
