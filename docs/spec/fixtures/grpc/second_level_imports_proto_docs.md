# Documentation: second_level_imports.proto

## File Metadata

- **Path**: `spec/fixtures/grpc/second_level_imports.proto`
- **Size**: 133 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```
syntax = "proto3";

import "direct_imports.proto";

service Added {
  rpc Final(hello.HelloRequest) returns (hello.HelloResponse);
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:57.347727Z

---
*Auto-generated documentation*
