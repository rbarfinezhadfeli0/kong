# Documentation: direct_imports.proto

## File Metadata

- **Path**: `spec/fixtures/grpc/direct_imports.proto`
- **Size**: 126 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```
syntax = "proto3";

import "helloworld.proto";

service Own {
  rpc Open(hello.HelloRequest) returns (hello.HelloResponse);
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:57.317523Z

---
*Auto-generated documentation*
