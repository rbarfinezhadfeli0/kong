# Documentation: ada_repositories.bzl

## File Metadata

- **Path**: `build/openresty/ada/ada_repositories.bzl`
- **Size**: 615 bytes
- **Lines**: 20
- **Type**: text

## Original Source

```
"""A module defining the third party dependency Ada"""

load("@bazel_tools//tools/build_defs/repo:http.bzl", "http_archive")
load("@bazel_tools//tools/build_defs/repo:utils.bzl", "maybe")
load("@kong_bindings//:variables.bzl", "KONG_VAR")

def ada_repositories():
    """Defines the ada repository"""

    version = KONG_VAR["ADA"]

    maybe(
        http_archive,
        name = "ada",
        sha256 = KONG_VAR["ADA_SHA256"],
        url = "https://github.com/ada-url/ada/releases/download/v" + version + "/singleheader.zip",
        type = "zip",
        build_file = "//build/openresty/ada:BUILD.bazel",
    )

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.286265Z

---
*Auto-generated documentation*
