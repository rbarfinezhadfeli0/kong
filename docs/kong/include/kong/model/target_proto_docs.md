# Documentation: target.proto

## File Metadata

- **Path**: `kong/include/kong/model/target.proto`
- **Size**: 312 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```
syntax = "proto3";

option go_package = "github.com/kong/koko/internal/gen/wrpc/kong/model;model";

package kong.model;

import "kong/model/upstream.proto";

message Target {
  int32 created_at = 1;
  string id = 2;
  string target = 3;
  int32 weight = 4;
  repeated string tags = 5;
  Upstream upstream = 6;
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:40.714119Z

---
*Auto-generated documentation*
