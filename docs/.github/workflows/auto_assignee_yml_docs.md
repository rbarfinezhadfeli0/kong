# Documentation: auto-assignee.yml

## File Metadata

- **Path**: `.github/workflows/auto-assignee.yml`
- **Size**: 483 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```yaml
name: Add assignee to PRs
on:
  pull_request:
    types: [ opened, reopened ]
permissions:
  pull-requests: write
jobs:
  assign-author:
    runs-on: ubuntu-latest
    steps:
      - name: assign-author
        # ignore the pull requests opened from PR because token is not correct
        if: github.event.pull_request.head.repo.full_name == github.repository && github.actor != 'dependabot[bot]'
        uses: toshimaru/auto-author-assign@ebd30f10fb56e46eb0759a14951f36991426fed0


```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `PR`

## Notes

- Generated: 2025-11-15T12:43:21.223578Z

---
*Auto-generated documentation*
