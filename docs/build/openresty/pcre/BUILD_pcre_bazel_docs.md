# Documentation: BUILD.pcre.bazel

## File Metadata

- **Path**: `build/openresty/pcre/BUILD.pcre.bazel`
- **Size**: 1061 bytes
- **Lines**: 38
- **Type**: text

## Original Source

```
load("@kong_bindings//:variables.bzl", "KONG_VAR")
load("@rules_foreign_cc//foreign_cc:defs.bzl", "cmake")

filegroup(
    name = "all_srcs",
    srcs = glob(
        include = ["**"],
        exclude = ["*.bazel"],
    ),
)

# pcre cmake detects cross compile automatically
cmake(
    name = "pcre",
    build_args = [
        "--",  # <- Pass remaining options to the native tool.
        "-j" + KONG_VAR["NPROC"],
    ],
    cache_entries = {
        "CMAKE_C_FLAGS": "${CMAKE_C_FLAGS:-} -fPIC",
        "PCRE2_SUPPORT_JIT": "ON",  # enable JIT support for pcre2_jit_compile
        "PCRE2_BUILD_PCRE2GREP": "OFF",  # we don't need the cli binary
        "PCRE2_BUILD_TESTS": "OFF",  # test doesn't compile on aarch64-linux-gnu (cross)
        "CMAKE_INSTALL_LIBDIR": "lib",  # force distros that uses lib64 (rhel family) to use lib
    },
    lib_source = ":all_srcs",
    out_static_libs = ["libpcre2-8.a"],
    visibility = ["//visibility:public"],
)

filegroup(
    name = "pcre_dir",
    srcs = [
        ":pcre",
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

- Generated: 2025-11-15T12:43:32.323220Z

---
*Auto-generated documentation*
