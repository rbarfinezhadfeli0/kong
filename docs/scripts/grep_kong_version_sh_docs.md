# Documentation: grep-kong-version.sh

## File Metadata

- **Path**: `scripts/grep-kong-version.sh`
- **Size**: 425 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```bash
#!/usr/bin/env bash

# unofficial strict mode
set -euo pipefail

kong_version=$(grep -E '^\s*(major|minor|patch)\s*=' kong/meta.lua \
    | sed -E 's/[^0-9]*([0-9]+).*/\1/' \
    | paste -sd. -)

if test -f "kong/enterprise_edition/meta.lua"; then
    ee_patch=$(grep -o -E 'ee_patch[ \t]+=[ \t]+[0-9]+' kong/enterprise_edition/meta.lua | awk '{print $3}')
    kong_version="$kong_version.$ee_patch"
fi

echo "$kong_version"

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:46.884666Z

---
*Auto-generated documentation*
