# Documentation: 01-crypto_spec.lua

## File Metadata

- **Path**: `spec/03-plugins/10-basic-auth/01-crypto_spec.lua`
- **Size**: 671 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```lua
local crypto = require "kong.plugins.basic-auth.crypto"

describe("Plugin: basic-auth (crypto)", function()
  it("hashs a credential with consumer_id salt", function()
    local value = crypto.hash("id123", "pass123")
    assert.is_string(value)
    assert.equals(40, #value)
    assert.equals(crypto.hash("id123", "pass123"), crypto.hash("id123", "pass123"))
  end)

  it("substitutes empty string for password equal to nil", function()
    assert.equals(crypto.hash("id123"), crypto.hash("id123", ""))
  end)

  it("substitutes empty string for password equal to ngx.null", function()
    assert.equals(crypto.hash("id123"), crypto.hash("id123", ngx.null))
  end)
end)

```

## Overview

Source code file.

## Components

- 4 function(s)

## Dependencies

- `kong.plugins.basic-auth.crypto`

## Notes

- Generated: 2025-11-15T12:43:50.844286Z

---
*Auto-generated documentation*
