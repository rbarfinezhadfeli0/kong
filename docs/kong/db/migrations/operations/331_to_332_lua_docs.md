# Documentation: 331_to_332.lua

## File Metadata

- **Path**: `kong/db/migrations/operations/331_to_332.lua`
- **Size**: 1821 bytes
- **Lines**: 69
- **Type**: text

## Original Source

```lua
-- Helper module for 331_to_332 migration operations.
--
-- Operations are versioned and specific to a migration so they remain
-- fixed in time and are not modified for use in future migrations.
--
-- If you want to reuse these operations in a future migration,
-- copy the functions over to a new versioned module.


local function render(template, keys)
  return (template:gsub("$%(([A-Z_]+)%)", keys))
end


--------------------------------------------------------------------------------
-- Postgres operations for Workspace migration
--------------------------------------------------------------------------------


local postgres = {

  up = {},

  teardown = {

    ------------------------------------------------------------------------------
    -- General function to fixup a plugin configuration
    fixup_plugin_config = function(_, connector, plugin_name, fixup_fn)
      local pgmoon_json = require("pgmoon.json")
      local select_plugin = render(
        "SELECT id, name, config FROM plugins WHERE name = '$(NAME)'", {
          NAME = plugin_name
        })

      local plugins, err = connector:query(select_plugin)
      if not plugins then
        return nil, err
      end

      for _, plugin in ipairs(plugins) do
        local fix = fixup_fn(plugin.config)
        if fix then
          local sql = render(
            "UPDATE plugins SET config = $(NEW_CONFIG)::jsonb WHERE id = '$(ID)'", {
              NEW_CONFIG = pgmoon_json.encode_json(plugin.config),
              ID = plugin.id,
            })

          local _, err = connector:query(sql)
          if err then
            return nil, err
          end
        end
      end

      return true
    end,
  },

}


--------------------------------------------------------------------------------


return {
  postgres = postgres,
}

```

## Overview

Source code file.

## Components

- 3 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:39.509533Z

---
*Auto-generated documentation*
