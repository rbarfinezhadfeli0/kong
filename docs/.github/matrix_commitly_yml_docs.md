# Documentation: matrix-commitly.yml

## File Metadata

- **Path**: `.github/matrix-commitly.yml`
- **Size**: 412 bytes
- **Lines**: 25
- **Type**: text

## Original Source

```yaml
# please see matrix-full.yml for meaning of each field
build-packages:
- label: ubuntu-24.04
  image: ubuntu:24.04
  package: deb
  check-manifest-suite: ubuntu-24.04-amd64

build-images:
- label: ubuntu
  base-image: ubuntu:24.04
  package: deb
  artifact-from: ubuntu-24.04

smoke-tests:
- label: ubuntu

scan-vulnerabilities:
- label: ubuntu

release-packages:

release-images:
- label: ubuntu
  package: deb

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.219253Z

---
*Auto-generated documentation*
