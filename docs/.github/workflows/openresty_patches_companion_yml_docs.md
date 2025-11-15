# Documentation: openresty-patches-companion.yml

## File Metadata

- **Path**: `.github/workflows/openresty-patches-companion.yml`
- **Size**: 779 bytes
- **Lines**: 22
- **Type**: text

## Original Source

```yaml
name: Openresty patches review companion
on:
  pull_request:
    paths:
    - 'build/openresty/patches/**'

jobs:
  create-pr:
    runs-on: ubuntu-latest
    steps:
      - name: Dispatch the workflow
        if: ${{ github.repository_owner == 'Kong' }}
        uses: benc-uk/workflow-dispatch@25b02cc069be46d637e8fe2f1e8484008e9e9609 # v1
        with:
          workflow: create-pr.yml
          repo: kong/openresty-patches-review
          ref: master
          token: ${{ secrets.PAT }}
          inputs: |
            {"pr-branch":"${{ github.event.pull_request.head.repo.owner.login }}:${{ github.head_ref }}", "pr-base":"${{ github.base_ref }}", "ee":${{ contains(github.repository, 'kong-ee') && 'true' || 'false' }}, "pr-id":"${{ github.event.pull_request.number }}"}


```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.237812Z

---
*Auto-generated documentation*
