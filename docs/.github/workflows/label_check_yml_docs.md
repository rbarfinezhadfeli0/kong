# Documentation: label-check.yml

## File Metadata

- **Path**: `.github/workflows/label-check.yml`
- **Size**: 451 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```yaml
name: Pull Request Label Checker
on:
  pull_request:
    types: [opened, edited, synchronize, labeled, unlabeled]
jobs:
  check-labels:
    name: prevent merge labels
    runs-on: ubuntu-latest

    steps:
    - name: backport master label found
      run: echo "Please do not backport into master, instead, create a PR targeting master and backport from it instead."; exit 1
      if: ${{ contains(github.event.*.labels.*.name, 'backport master') }}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `it`

## Notes

- Generated: 2025-11-15T12:43:21.235180Z

---
*Auto-generated documentation*
