# Documentation: vault_loader.lua

## File Metadata

- **Path**: `kong/db/schema/vault_loader.lua`
- **Size**: 870 bytes
- **Lines**: 36
- **Type**: text

## Original Source

```lua
local MetaSchema = require "kong.db.schema.metaschema"
local Entity = require "kong.db.schema.entity"
local load_module_if_exists = require "kong.tools.module".load_module_if_exists


local tostring = tostring


local vault_loader = {}


function vault_loader.load_subschema(parent_schema, vault, errors)
  local vault_schema = "kong.vaults." .. vault .. ".schema"
  local ok, schema = load_module_if_exists(vault_schema)
  if not ok then
    return nil, "no configuration schema found for vault: " .. vault
  end

  local err_t
  ok, err_t = MetaSchema.MetaSubSchema:validate(schema)
  if not ok then
    return nil, tostring(errors:schema_violation(err_t))
  end

  local err
  ok, err = Entity.new_subschema(parent_schema, vault, schema)
  if not ok then
    return nil, "error initializing schema for vault: " .. err
  end

  return schema
end


return vault_loader

```

## Overview

Schema definition file.

## Components

- 1 function(s)

## Dependencies

- `kong.tools.module`
- `kong.db.schema.metaschema`
- `kong.db.schema.entity`

## Notes

- Generated: 2025-11-15T12:43:40.660745Z

---
*Auto-generated documentation*
