# Documentation: BUILD.lua.bazel

## File Metadata

- **Path**: `build/luarocks/lua/BUILD.lua.bazel`
- **Size**: 630 bytes
- **Lines**: 32
- **Type**: text

## Original Source

```
load("@kong_bindings//:variables.bzl", "KONG_VAR")
load("@rules_foreign_cc//foreign_cc:defs.bzl", "make")

filegroup(
    name = "all_srcs",
    srcs = glob(
        include = ["**"],
        exclude = ["*.bazel"],
    ),
)

make(
    name = "lua",
    lib_source = ":all_srcs",
    out_binaries = [
        "lua",
    ],
    targets = [
        "posix -j" + KONG_VAR["NPROC"],  # use posix instead linux to be able to cross compile
        "install INSTALL_TOP=$$INSTALLDIR",
    ],
    visibility = ["//visibility:public"],
)

filegroup(
    name = "lua_dir",
    srcs = [
        ":lua",
    ],
    output_group = "gen_dir",
)

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.270317Z

---
*Auto-generated documentation*
