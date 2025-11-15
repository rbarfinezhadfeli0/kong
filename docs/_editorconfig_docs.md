# Documentation: .editorconfig

## File Metadata

- **Path**: `.editorconfig`
- **Size**: 672 bytes
- **Lines**: 35
- **Type**: text

## Original Source

```
root                     = true

[*]
end_of_line              = lf
insert_final_newline     = true
trim_trailing_whitespace = true
charset                  = utf-8

[*.lua]
indent_style             = space
indent_size              = 2

[kong/templates/nginx*]
indent_style             = space
indent_size              = 4

[*.template]
indent_style             = space
indent_size              = 4

[Makefile]
indent_style             = tab

[bin/kong]
indent_style             = space
indent_size              = 2

[bin/busted]
indent_style             = space
indent_size              = 2

[bin/kong-health]
indent_style             = space
indent_size              = 2

```

## Overview

Configuration file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.212182Z

---
*Auto-generated documentation*
