# Documentation: BUILD

## File Metadata

- **Path**: `build/platforms/distro/BUILD`
- **Size**: 634 bytes
- **Lines**: 32
- **Type**: text

## Original Source

```
constraint_setting(name = "distro")

constraint_value(
    name = "generic",
    constraint_setting = ":distro",
    visibility = ["//visibility:public"],
)

constraint_value(
    name = "rhel9",
    constraint_setting = ":distro",
    visibility = ["//visibility:public"],
)

constraint_value(
    name = "rhel8",
    constraint_setting = ":distro",
    visibility = ["//visibility:public"],
)

constraint_value(
    name = "aws2023",
    constraint_setting = ":distro",
    visibility = ["//visibility:public"],
)

constraint_value(
    name = "aws2",
    constraint_setting = ":distro",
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

- Generated: 2025-11-15T12:43:32.347030Z

---
*Auto-generated documentation*
