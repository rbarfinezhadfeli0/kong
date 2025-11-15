# Documentation: helpers-outside-of-setup-test.yml

## File Metadata

- **Path**: `.ci/ast-grep/tests/helpers-outside-of-setup-test.yml`
- **Size**: 3014 bytes
- **Lines**: 147
- **Type**: text

## Original Source

```yaml
id: helpers-outside-of-setup

valid:
  # inside `lazy_setup()`
  - |
    lazy_setup(function()
      local a = 123
      local port = helpers.get_available_port()
    end)

  # inside `setup()`
  - |
    setup(function()
      local a = 123
      local port = helpers.get_available_port()
    end)

  # inside `it()`
  - |
    it(function()
      local a = 123
      local port = helpers.get_available_port()
    end)

  # inside a local function (declaration)
  - |
    describe("foo", function()
      local port

      local function my_setup()
        port = helpers.get_available_port()
      end

      local function my_setup_with_opts(opts)
        port = helpers.get_available_port()
      end

      lazy_setup(function()
        my_setup()
        my_setup_with_opts({})
      end)
    end)

  # inside a local function (declaration + assignment)
  - |
    describe("foo", function()
      local port

      local my_setup = function()
        port = helpers.get_available_port()
      end

      local my_setup_with_opts = function(opts)
        port = helpers.get_available_port()
      end

      lazy_setup(function()
        my_setup()
        my_setup_with_opts({})
      end)
    end)

  # inside a non-local function (declaration + assignment)
  - |
    local my_setup, my_setup_with_opts

    describe("foo", function()
      local port

      my_setup = function()
        port = helpers.get_available_port()
      end

      my_setup_with_opts = function(opts)
        port = helpers.get_available_port()
      end

      lazy_setup(function()
        my_setup()
        my_setup_with_opts({})
      end)
    end)

  # inside require"spec.upgrade_helpers".setup
  - |
    local uh = require "spec.upgrade_helpers"

    describe("my test", function()
      local port

      uh.setup(function()
        port = helpers.get_available_port()
      end)
    end)

  # inside require("spec.upgrade_helpers").setup
  - |
    local uh = require("spec.upgrade_helpers")

    describe("my test", function()
      local port

      uh.setup(function()
        port = helpers.get_available_port()
      end)
    end)

invalid:
  # at the outermost scope
  - |
    local a = 123
    local port = helpers.get_available_port()

  # inside some strategy iterator thing
  - |
    for , strategy in helpers.each_strategy() do
      local a = 123
      local port = helpers.get_available_port()

      describe("my test", function()
        -- ...
      end)
    end

  # inside describe() inside some iterator
  - |
    describe("my test", function()
      for , strategy in helpers.each_strategy() do
        local a = 123
        local port = helpers.get_available_port()
      end
    end)

  # directly inside `describe()` (no label)
  - |
    describe(function()
      local a = 123
      local port = helpers.get_available_port()
    end)

  # directly inside `describe()` (with label)
  - |
    describe("my test", function()
      local a = 123
      local port = helpers.get_available_port()
    end)

```

## Overview

Test file containing test cases.

## Components

- 26 function(s)

## Dependencies

- `spec.upgrade_helpers`

## Notes

- Generated: 2025-11-15T12:43:21.206528Z

---
*Auto-generated documentation*
