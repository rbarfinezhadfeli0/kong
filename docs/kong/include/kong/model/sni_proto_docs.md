# Documentation: sni.proto

## File Metadata

- **Path**: `kong/include/kong/model/sni.proto`
- **Size**: 296 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```
syntax = "proto3";

option go_package = "github.com/kong/koko/internal/gen/wrpc/kong/model;model";

package kong.model;

import "kong/model/certificate.proto";

message SNI {
  string id = 1;
  string name = 2;
  int32 created_at = 3;
  Certificate certificate = 4;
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

- Generated: 2025-11-15T12:43:40.713128Z

---
*Auto-generated documentation*
