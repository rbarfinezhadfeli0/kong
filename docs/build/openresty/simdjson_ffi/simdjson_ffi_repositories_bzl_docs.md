# Documentation: simdjson_ffi_repositories.bzl

## File Metadata

- **Path**: `build/openresty/simdjson_ffi/simdjson_ffi_repositories.bzl`
- **Size**: 382 bytes
- **Lines**: 12
- **Type**: text

## Original Source

```
"""A module defining the dependency lua-resty-simdjson"""

load("@kong_bindings//:variables.bzl", "KONG_VAR")
load("//build:build_system.bzl", "git_or_local_repository")

def simdjson_ffi_repositories():
    git_or_local_repository(
        name = "simdjson_ffi",
        branch = KONG_VAR["LUA_RESTY_SIMDJSON"],
        remote = "https://github.com/Kong/lua-resty-simdjson",
    )

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.327610Z

---
*Auto-generated documentation*
