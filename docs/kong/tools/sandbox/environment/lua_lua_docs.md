# Documentation: lua.lua

## File Metadata

- **Path**: `kong/tools/sandbox/environment/lua.lua`
- **Size**: 1135 bytes
- **Lines**: 32
- **Type**: text

## Original Source

```lua
return [[
_VERSION assert   error ipairs next   pairs pcall print select
tonumber tostring type  unpack xpcall

bit.arshift bit.band bit.bnot bit.bor    bit.bswap bit.bxor
bit.lshift  bit.rol  bit.ror  bit.rshift bit.tobit bit.tohex

coroutine.create coroutine.resume coroutine.running
coroutine.status coroutine.wrap   coroutine.yield

io.type

jit.os jit.arch jit.version jit.version_num

math.abs   math.acos math.asin  math.atan math.atan2 math.ceil
math.cos   math.cosh math.deg   math.exp  math.floor math.fmod
math.frexp math.huge math.ldexp math.log  math.log10 math.max
math.min   math.modf math.pi    math.pow  math.rad   math.random
math.sin   math.sinh math.sqrt  math.tan  math.tanh

os.clock os.date os.difftime os.time

string.byte    string.char string.find  string.format string.gmatch
string.gsub    string.len  string.lower string.match  string.rep
string.reverse string.sub  string.upper

table.clear table.clone  table.concat  table.foreach table.foreachi
table.getn  table.insert table.isarray table.isempty table.maxn
table.move  table.new    table.nkeys   table.pack    table.remove
table.sort  table.unpack
]]

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:45.718649Z

---
*Auto-generated documentation*
