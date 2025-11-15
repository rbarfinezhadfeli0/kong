# Documentation: consumer.proto

## File Metadata

- **Path**: `kong/include/kong/model/consumer.proto`
- **Size**: 258 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```
syntax = "proto3";

option go_package = "github.com/kong/koko/internal/gen/wrpc/kong/model;model";

package kong.model;

message Consumer {
  string id = 1;
  string custom_id = 2;
  string username = 3;
  int32 created_at = 4;
  repeated string tags = 5;
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:40.707674Z

---
*Auto-generated documentation*
