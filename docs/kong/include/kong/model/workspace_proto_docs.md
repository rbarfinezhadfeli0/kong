# Documentation: workspace.proto

## File Metadata

- **Path**: `kong/include/kong/model/workspace.proto`
- **Size**: 225 bytes
- **Lines**: 13
- **Type**: text

## Original Source

```
syntax = "proto3";

option go_package = "github.com/kong/koko/internal/gen/wrpc/kong/model;model";

package kong.model;

message Workspace {
  string id = 1;
  string name = 2;
  string comment = 3;
  int32 created_at = 4;
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:40.715808Z

---
*Auto-generated documentation*
