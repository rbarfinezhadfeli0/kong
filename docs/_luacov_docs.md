# Documentation: .luacov

## File Metadata

- **Path**: `.luacov`
- **Size**: 185 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```
return {

  includeuntestedfiles = {
    "kong/",
  },
  runreport = true,

  include = {
    "kong$",
    "kong%/.+$",
  },

  exclude = {
    "bazel%-bin/build",
    "^spec/",
  }

}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.247489Z

---
*Auto-generated documentation*
