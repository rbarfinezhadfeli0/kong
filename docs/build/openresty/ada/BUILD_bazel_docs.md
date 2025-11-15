# Documentation: BUILD.bazel

## File Metadata

- **Path**: `build/openresty/ada/BUILD.bazel`
- **Size**: 289 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```
cc_library(
    name = "ada-lib",
    srcs = ["ada.cpp"],
    hdrs = [
        "ada.h",
        "ada_c.h",
    ],
    copts = [
        "-std=c++17",
    ],
    linkstatic = True,
)

cc_shared_library(
    name = "ada",
    visibility = ["//visibility:public"],
    deps = [":ada-lib"],
)

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.285564Z

---
*Auto-generated documentation*
