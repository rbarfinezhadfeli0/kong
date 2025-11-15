# Documentation: variables.bzl

## File Metadata

- **Path**: `build/openresty/wasmx/filters/variables.bzl`
- **Size**: 193 bytes
- **Lines**: 12
- **Type**: text

## Original Source

```
"""
A list of wasm filters.
"""

WASM_FILTERS = []

WASM_FILTERS_TARGETS = [
    "@%s-%s//file" % (filter["name"], file)
    for filter in WASM_FILTERS
    for file in filter["files"].keys()
]

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.334278Z

---
*Auto-generated documentation*
