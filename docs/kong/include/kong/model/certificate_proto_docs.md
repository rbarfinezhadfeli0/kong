# Documentation: certificate.proto

## File Metadata

- **Path**: `kong/include/kong/model/certificate.proto`
- **Size**: 296 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```
syntax = "proto3";

option go_package = "github.com/kong/koko/internal/gen/wrpc/kong/model;model";

package kong.model;

message Certificate {
  string id = 1;
  string cert = 2;
  string key = 3;
  string cert_alt = 4;
  string key_alt = 5;
  int32 created_at = 6;
  repeated string tags = 7;
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:40.706010Z

---
*Auto-generated documentation*
