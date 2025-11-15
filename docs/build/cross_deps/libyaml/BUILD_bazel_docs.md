# Documentation: BUILD.bazel

## File Metadata

- **Path**: `build/cross_deps/libyaml/BUILD.bazel`
- **Size**: 294 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```
load("@bazel_skylib//rules:build_test.bzl", "build_test")

exports_files(
    [
        "BUILD.libyaml.bazel",
    ],
    visibility = ["//visibility:public"],
)

build_test(
    name = "build",
    targets = [
        "@cross_deps_libyaml//:libyaml",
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

- Generated: 2025-11-15T12:43:21.371776Z

---
*Auto-generated documentation*
