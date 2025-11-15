# Documentation: changelog-validation.yml

## File Metadata

- **Path**: `.github/workflows/changelog-validation.yml`
- **Size**: 386 bytes
- **Lines**: 18
- **Type**: text

## Original Source

```yaml
name: Changelog Validation

on:
  pull_request:
    types: [ opened, synchronize ]

jobs:
  validate-changelog:
    name: Validate changelog
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Validate changelogs
        uses: Kong/gateway-changelog@bc389e6bcc015b3560c4d1024a3782331602a0f6
        with:
          files: changelog/unreleased/*/*.yml

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.231495Z

---
*Auto-generated documentation*
