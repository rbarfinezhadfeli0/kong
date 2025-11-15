# Documentation: BUILD.bazel

## File Metadata

- **Path**: `build/luarocks/lua/BUILD.bazel`
- **Size**: 271 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```
load("@bazel_skylib//rules:build_test.bzl", "build_test")

exports_files(
    [
        "BUILD.lua.bazel",
    ],
    visibility = ["//visibility:public"],
)

build_test(
    name = "build",
    targets = [
        "@lua//:lua",
    ],
    visibility = ["//:__pkg__"],
)

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.269248Z

---
*Auto-generated documentation*
