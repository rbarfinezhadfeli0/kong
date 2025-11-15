# Documentation: repositories.bzl

## File Metadata

- **Path**: `build/libexpat/repositories.bzl`
- **Size**: 727 bytes
- **Lines**: 21
- **Type**: text

## Original Source

```
"""A module defining the third party dependency OpenResty"""

load("@bazel_tools//tools/build_defs/repo:http.bzl", "http_archive")
load("@bazel_tools//tools/build_defs/repo:utils.bzl", "maybe")
load("@kong_bindings//:variables.bzl", "KONG_VAR")

def libexpat_repositories():
    """Defines the libexpat repository"""

    version = KONG_VAR["LIBEXPAT"]
    tag = "R_" + version.replace(".", "_")

    maybe(
        http_archive,
        name = "libexpat",
        url = "https://github.com/libexpat/libexpat/releases/download/" + tag + "/expat-" + version + ".tar.gz",
        sha256 = KONG_VAR["LIBEXPAT_SHA256"],
        strip_prefix = "expat-" + version,
        build_file = "//build/libexpat:BUILD.libexpat.bazel",
    )

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.265680Z

---
*Auto-generated documentation*
