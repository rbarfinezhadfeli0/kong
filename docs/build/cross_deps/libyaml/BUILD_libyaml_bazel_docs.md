# Documentation: BUILD.libyaml.bazel

## File Metadata

- **Path**: `build/cross_deps/libyaml/BUILD.libyaml.bazel`
- **Size**: 805 bytes
- **Lines**: 33
- **Type**: text

## Original Source

```
load("@kong_bindings//:variables.bzl", "KONG_VAR")
load("@rules_foreign_cc//foreign_cc:defs.bzl", "configure_make")

filegroup(
    name = "all_srcs",
    srcs = glob(
        include = ["**"],
        exclude = ["*.bazel"],
    ),
)

configure_make(
    name = "libyaml",
    configure_command = "configure",
    configure_in_place = True,
    configure_xcompile = True,  # use automatic cross compile detection
    lib_source = ":all_srcs",
    # out_lib_dir = "lib",
    out_shared_libs = select({
        "@platforms//os:macos": [
            "libyaml-0.2.dylib",
        ],
        "//conditions:default": [
            "libyaml-0.so.2",
        ],
    }),
    targets = [
        "-j" + KONG_VAR["NPROC"],
        "install -j" + KONG_VAR["NPROC"],
    ],
    visibility = ["//visibility:public"],
)

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.372687Z

---
*Auto-generated documentation*
