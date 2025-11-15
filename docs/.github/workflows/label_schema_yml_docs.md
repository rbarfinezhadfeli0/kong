# Documentation: label-schema.yml

## File Metadata

- **Path**: `.github/workflows/label-schema.yml`
- **Size**: 672 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```yaml
name: Pull Request Schema Labeler
on:
  pull_request:
    types: [opened, edited, labeled, unlabeled]
jobs:
  schema-change-labels:
    if: "${{ contains(github.event.*.labels.*.name, 'schema-change-noteworthy') }}"
    runs-on: ubuntu-latest
    steps:
    - name: Schema change label found
      uses: Kong/action-slack-notify@bd750854aaf93c5c6f69799bf813c40e7786368a # v2_node20
      continue-on-error: true
      env:
        SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK_SCHEMA_CHANGE }}
        SLACK_MESSAGE: ${{ github.event.pull_request.title }}
        SLACK_FOOTER: "<${{ github.server_url }}/${{ github.repository }}/pull/${{ github.event.pull_request.number }}>"

```

## Overview

Schema definition file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.236459Z

---
*Auto-generated documentation*
