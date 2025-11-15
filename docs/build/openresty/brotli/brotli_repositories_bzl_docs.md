# Documentation: brotli_repositories.bzl

## File Metadata

- **Path**: `build/openresty/brotli/brotli_repositories.bzl`
- **Size**: 408 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```
"""A module defining the dependency """

load("@bazel_tools//tools/build_defs/repo:utils.bzl", "maybe")
load("@kong_bindings//:variables.bzl", "KONG_VAR")
load("//build:build_system.bzl", "git_or_local_repository")

def brotli_repositories():
    maybe(
        git_or_local_repository,
        name = "brotli",
        branch = KONG_VAR["BROTLI"],
        remote = "https://github.com/google/brotli",
    )

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.289191Z

---
*Auto-generated documentation*
