# Documentation: 02-schema_spec.lua

## File Metadata

- **Path**: `spec/03-plugins/04-file-log/02-schema_spec.lua`
- **Size**: 3605 bytes
- **Lines**: 173
- **Type**: text

## Original Source

```lua
local Schema = require("kong.db.schema")

describe("Plugin: file-log (schema)", function()

  local tests = {
    {
      name = "path is required",
      input = {
        reopen = true
      },
      output = nil,
      error = {
        config = {
          path = "required field missing"
        }
      }
    },
    ----------------------------------------
    {
      name = "rejects invalid filename includes *",
      input = {
        path = "/ovo*",
        reopen = true
      },
      output = nil,
      error = {
        config = {
          path = "not a valid filename"
        }
      }
    },
    ----------------------------------------
    {
      name = "rejects invalid filename includes `",
      input = {
        path = "/ovo`",
        reopen = true
      },
      output = nil,
      error = {
        config = {
          path = "not a valid filename"
        }
      }
    },
    ----------------------------------------
    {
      name = "rejects invalid filename includes &",
      input = {
        path = "test&thing",
        reopen = true
      },
      output = nil,
      error = {
        config = {
          path = "not a valid filename"
        }
      }
    },
    ----------------------------------------
    {
      name = "rejects invalid filename includes %",
      input = {
        path = "test%thing",
        reopen = true
      },
      output = nil,
      error = {
        config = {
          path = "not a valid filename"
        }
      }
    },
    ----------------------------------------
    {
      name = "rejects invalid filename includes \\",
      input = {
        path = "test\\thing",
        reopen = true
      },
      output = nil,
      error = {
        config = {
          path = "not a valid filename"
        }
      }
    },
    ----------------------------------------
    {
      name = "beginning spaces are not allowed",
      input = {
        path = " /ovo",
        reopen = true
      },
      output = nil,
      error = {
        config = {
          path = "not a valid filename"
        }
      }
    },
    -- ----------------------------------------
    {
      name = "trailing spaces are not allowed",
      input = {
        path = "/ovo  ",
        reopen = true
      },
      output = nil,
      error = {
        config = {
          path = "not a valid filename"
        }
      }
    },
    ----------------------------------------
    {
      name = "accept valid filename that includes space",
      input = {
        path = "/o vo.loga",
        reopen = true
      },
      output = true,
      error = nil,
    },
    ------------------------------------
    {
      name = "accepts valid filename",
      input = {
        path = "/tmp/log.txt",
        reopen = true
      },
      output = true,
      error = nil,
    },
    ----------------------------------------
    {
      name = "accepts custom fields set by lua code",
      input = {
        path = "/tmp/log.txt",
        custom_fields_by_lua = {
          foo = "return 'bar'",
        }
      },
      output = true,
      error = nil,
    },
  }

  local file_log_schema

  lazy_setup(function()
    _G.kong = {
      configuration = {
        untrusted_lua = "sandbox"
      }
    }

    file_log_schema = Schema.new(require("kong.plugins.file-log.schema"))
  end)

  for _, t in ipairs(tests) do
    it(t.name, function()
      local output, err = file_log_schema:validate({
        protocols = { "http" },
        config = t.input
      })
      assert.same(t.error, err)
      assert.same(t.output, output)
    end)
  end
end)

```

## Overview

Schema definition file.

## Components

- 3 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:50.817025Z

---
*Auto-generated documentation*
