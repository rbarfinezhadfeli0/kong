# Documentation: hello.proto

## File Metadata

- **Path**: `spec/fixtures/grpc/hello.proto`
- **Size**: 522 bytes
- **Lines**: 22
- **Type**: text

## Original Source

```
// from https://github.com/moul/pb
// based on https://grpc.io/docs/guides/concepts.html

syntax = "proto2";

package hello;

service HelloService {
  rpc SayHello(HelloRequest) returns (HelloResponse);
  rpc LotsOfReplies(HelloRequest) returns (stream HelloResponse);
  rpc LotsOfGreetings(stream HelloRequest) returns (HelloResponse);
  rpc BidiHello(stream HelloRequest) returns (stream HelloResponse);
}

message HelloRequest {
  optional string greeting = 1;
}

message HelloResponse {
  required string reply = 1;
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `https`

## Notes

- Generated: 2025-11-15T12:43:57.345930Z

---
*Auto-generated documentation*
