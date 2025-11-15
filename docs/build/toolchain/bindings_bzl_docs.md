# Documentation: bindings.bzl

## File Metadata

- **Path**: `build/toolchain/bindings.bzl`
- **Size**: 297 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```
"""
Global variables
"""

def _load_bindings_impl(ctx):
    root = "/".join(ctx.execute(["pwd"]).stdout.split("/")[:-1])

    ctx.file("BUILD.bazel", "")
    ctx.file("variables.bzl", "INTERNAL_ROOT = \"%s\"\n" % root)

load_bindings = repository_rule(
    implementation = _load_bindings_impl,
)

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.354456Z

---
*Auto-generated documentation*
