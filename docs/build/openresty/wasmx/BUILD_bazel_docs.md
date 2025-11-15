# Documentation: BUILD.bazel

## File Metadata

- **Path**: `build/openresty/wasmx/BUILD.bazel`
- **Size**: 1554 bytes
- **Lines**: 61
- **Type**: text

## Original Source

```
load("@bazel_skylib//rules:write_file.bzl", "write_file")

config_setting(
    name = "use_v8",
    flag_values = {
        "@kong//:wasmx": "true",
        "@kong//:wasm_runtime": "v8",
    },
)

config_setting(
    name = "use_wasmer",
    flag_values = {
        "@kong//:wasmx": "true",
        "@kong//:wasm_runtime": "wasmer",
    },
)

config_setting(
    name = "use_wasmtime",
    flag_values = {
        "@kong//:wasmx": "true",
        "@kong//:wasm_runtime": "wasmtime",
    },
)

# this works around an issue that occurs when installing/compiling the v8 wasm
# runtime engine, specifically: cargo/bazel/rules_foreign_cc decide ARFLAGS
# should be "rcsD cq ...", which is incorrect and results in ar thinking
# "cq" is a positional filename parameter-- casuing the install of the wabt-sys
# rust crate to fail when compiling wabt
#
# this works by impersonating ar, and only passing along 'rcsD' when it detects
# 'rcsd cq' as the first 2 positional parameters passed to "ar"
#
# this workaround is specifically only enabeld when targetting the v8 wasm
# runtime to minimize impact to the rest fo the build
#
# note that this dummy ar is technically in use for the entire openresty build,
# since we build wasm as part of that
write_file(
    name = "wasmx_v8_ar",
    out = "ar",
    content = ["""#!/usr/bin/env bash

if [[ "${1} ${2}" == 'rcsD cq' ]]; then

    touch /tmp/log
    echo "before: $@" >> /tmp/log

    shift 2
    extra='rcsD'

    echo "after: $@" >> /tmp/log
fi

/usr/bin/ar ${extra:-} $@
"""],
    is_executable = True,
)

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.331795Z

---
*Auto-generated documentation*
