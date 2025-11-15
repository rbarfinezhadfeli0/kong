# Documentation: config.ld

## File Metadata

- **Path**: `autodoc/pdk/ldoc/config.ld`
- **Size**: 357 bytes
- **Lines**: 22
- **Type**: text

## Original Source

```
project = "kong"
title = "Plugin Development Kit"
format = "markdown"
backtick_references = false
no_lua_ref = true
all = false
ext = "md"
template = true -- use the ldoc.ltp template in this folder
template_escape = ">"
no_space_before_args = true

custom_tags = {
  {
    "redirect",
    hidden = true,
  },
  {
    "phases",
    title = "Phases",
  },
}

```

## Overview

Configuration file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.353320Z

---
*Auto-generated documentation*
