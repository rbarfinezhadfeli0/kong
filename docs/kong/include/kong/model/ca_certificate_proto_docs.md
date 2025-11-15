# Documentation: ca_certificate.proto

## File Metadata

- **Path**: `kong/include/kong/model/ca_certificate.proto`
- **Size**: 261 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```
syntax = "proto3";

option go_package = "github.com/kong/koko/internal/gen/wrpc/kong/model;model";

package kong.model;

message CACertificate {
  string id = 1;
  string cert = 2;
  string cert_digest = 3;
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

- Generated: 2025-11-15T12:43:40.705168Z

---
*Auto-generated documentation*
