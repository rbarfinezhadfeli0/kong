# Documentation: luarocks_repositories.bzl

## File Metadata

- **Path**: `build/luarocks/luarocks_repositories.bzl`
- **Size**: 666 bytes
- **Lines**: 21
- **Type**: text

## Original Source

```
"""A module defining the third party dependency luarocks"""

load("@bazel_tools//tools/build_defs/repo:http.bzl", "http_archive")
load("//build/luarocks/lua:lua_repositories.bzl", "lua_repositories")
load("@kong_bindings//:variables.bzl", "KONG_VAR")

def luarocks_repositories():
    lua_repositories()

    version = KONG_VAR["LUAROCKS"]

    http_archive(
        name = "luarocks",
        build_file = "//build/luarocks:BUILD.luarocks.bazel",
        strip_prefix = "luarocks-" + version,
        sha256 = KONG_VAR["LUAROCKS_SHA256"],
        urls = [
            "https://luarocks.github.io/luarocks/releases/luarocks-" + version + ".tar.gz",
        ],
    )

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.273313Z

---
*Auto-generated documentation*
