# Documentation: labeler-v2.yml

## File Metadata

- **Path**: `.github/workflows/labeler-v2.yml`
- **Size**: 260 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```yaml
name: "Pull Request Labeler v2"
on:
- pull_request

jobs:
  labeler:
    if: ${{ !github.event.pull_request.head.repo.fork }}
    permissions:
      contents: read
      pull-requests: write
    runs-on: ubuntu-latest
    steps:
    - uses: actions/labeler@v5

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.237292Z

---
*Auto-generated documentation*
