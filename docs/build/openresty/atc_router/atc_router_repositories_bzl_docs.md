# Documentation: atc_router_repositories.bzl

## File Metadata

- **Path**: `build/openresty/atc_router/atc_router_repositories.bzl`
- **Size**: 430 bytes
- **Lines**: 13
- **Type**: text

## Original Source

```
"""A module defining the dependency atc-router"""

load("@kong_bindings//:variables.bzl", "KONG_VAR")
load("//build:build_system.bzl", "git_or_local_repository")

def atc_router_repositories():
    git_or_local_repository(
        name = "atc_router",
        branch = KONG_VAR["ATC_ROUTER"],
        remote = "https://github.com/Kong/atc-router",
        build_file = "//build/openresty/atc_router:BUILD.atc_router.bazel",
    )

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.287798Z

---
*Auto-generated documentation*
