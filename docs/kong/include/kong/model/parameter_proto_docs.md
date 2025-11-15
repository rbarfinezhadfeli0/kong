# Documentation: parameter.proto

## File Metadata

- **Path**: `kong/include/kong/model/parameter.proto`
- **Size**: 205 bytes
- **Lines**: 12
- **Type**: text

## Original Source

```
syntax = "proto3";

option go_package = "github.com/kong/koko/internal/gen/wrpc/kong/model;model";

package kong.model;

message Parameter {
  string key = 1;
  string value = 2;
  int32 created_at = 3;
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:40.708661Z

---
*Auto-generated documentation*
