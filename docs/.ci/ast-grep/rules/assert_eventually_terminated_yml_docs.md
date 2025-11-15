# Documentation: assert-eventually-terminated.yml

## File Metadata

- **Path**: `.ci/ast-grep/rules/assert-eventually-terminated.yml`
- **Size**: 843 bytes
- **Lines**: 37
- **Type**: text

## Original Source

```yaml
id: assert-eventually-terminated
language: lua
message: Unterminated eventual assertion
severity: error
note: |
  `assert.eventually()` does not perform any assertion unless followed
  by one of its terminator methods:
    * `is_truthy(message)`
    * `is_falsy(message)`
    * `has_error(message)`
    * `has_no_error(message)`

files:
  - '**/*_spec.lua'

rule:
  all:
    - kind: function_call
      pattern: $$$.eventually($$$)

    - has:
        kind: dot_index_expression
        any:
          - pattern: assert.$$$
          - pattern: luassert.$$$
        stopBy: end

    - not:
        inside:
          kind: function_call
          any:
            - pattern: $$$.is_truthy($$$)
            - pattern: $$$.is_falsy($$$)
            - pattern: $$$.has_error($$$)
            - pattern: $$$.has_no_error($$$)
          stopBy: end

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.200233Z

---
*Auto-generated documentation*
