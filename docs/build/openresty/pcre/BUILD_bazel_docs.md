# Documentation: BUILD.bazel

## File Metadata

- **Path**: `build/openresty/pcre/BUILD.bazel`
- **Size**: 274 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```
load("@bazel_skylib//rules:build_test.bzl", "build_test")

exports_files(
    [
        "BUILD.pcre.bazel",
    ],
    visibility = ["//visibility:public"],
)

build_test(
    name = "build",
    targets = [
        "@pcre//:pcre",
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

- Generated: 2025-11-15T12:43:32.321867Z

---
*Auto-generated documentation*
