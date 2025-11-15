# Documentation: BUILD.bazel

## File Metadata

- **Path**: `build/luarocks/BUILD.bazel`
- **Size**: 489 bytes
- **Lines**: 22
- **Type**: text

## Original Source

```
load("//build:build_system.bzl", "kong_rules_group")

exports_files(
    [
        "BUILD.luarocks.bazel",
        "luarocks_wrap_script.lua",
        "templates/luarocks_exec.sh",
        "templates/luarocks_make.sh",
        "templates/luarocks_target.sh",
    ],
    visibility = ["//visibility:public"],
)

kong_rules_group(
    name = "luarocks",
    propagates = [
        "@luarocks//:luarocks_make",
        "@luarocks//:luarocks_target",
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

- Generated: 2025-11-15T12:43:32.266864Z

---
*Auto-generated documentation*
