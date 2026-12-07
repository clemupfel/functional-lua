# Functional Lua (for recreational use only)

Purely functional Lua. Why use classes when you have closures?

# Table of Contents

- [Lua without Tables](#lua-without-tables)
- [Lua without Operators](#lua-without-operators)
- [Lua without Type Errors](#lua-without-type-errors)
- [Showcase](#showcase)
- [FAQs](#faqs)
  - [How do I install this?](#faq-how-do-i-install-this)
  - [Why would I use this?](#faq-why-would-i-use-this)
  - [Is it fast?](#faq-is-it-fast)
- [License](#license)

---

# Lua without Tables

Free yourself from the burden of having to use the `{}` characters when writing Lua code, instead use copious amounts of `:` to implement a routine as a chain of functors

```lua
-- standard Lua
local t = { 1, 2, 3, 4 }
for i, value in ipairs(t) do 
  t[i] = value + 1
end

local sum = 0
for _, value in ipairs(t) do
  sum = sum + value
end

print(sum)

-- functional Lua
Array(1, 2, 3, 4):add(1):sum():print()
```

# Lua without Operators

`+`, `-`, etc. are unnecessary bloat, instead express all unary or binary operations as functions

```lua
-- standard Lua
local x = math.sqrt(2) * (1 / 4) + math.pi

-- functional Lua
Scalar(2):sqrt():multiply(Scalar(4):reciprocal()):add(Pi())
```

# Lua without Type Errors

There is only one data type in functional Lua: function. If at all possible, it will internally convert values so an operation succeeds

```lua
Scalar(1):add("2"):print()
  -- Scalar(3)
  -- String("2") converted to Scalar(2) internally

Array(true, "1", nil):mean():print()
  -- Scalar(0.66666666666667)
  -- true converted to 1
  -- "1" converted to 1
  -- nil converted to 0
  -- mean(1, 1, 0) = 2 / 3 

String("foo"):replace(2, 1):as_array():print()
  -- Array("f", 1, "o")
```

# Showcase

(Ab)Use the full might of [LuaJIT 3.0 aka Mikescript](https://github.com/LuaJIT/LuaJIT/issues/1475), making the use of the `function` keyword no longer necessary.

### Solve the Basel Problem

```lua
-- sum of 1 / x^2 for x = 1, 1mil
limit = Series(1, 10e6, 1):apply(|x| -> x:square():reciprocal()):sum():print()
-- 1.6449339668473
```

### Concatenate all Characters 0-9, A-Z, a-z

```lua
valid_characters = Series(48, 57):append(Series(65, 90)):append(Series(97, 122)):from_ascii():concatenate():print()
-- 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz
```

### Mix Magenta with Black 50:50

```lua
-- mix magenta with black 50:50
dark_magenta = RGBA(1, 0, 1, 1):color_mix(RGBA(0, 0, 0, 1), 0.5):as_hex()
```
```
#800080
```

### Rotate a Vector

```lua
-- rotate the vector (0, 1) by 45° in 2d
rotated = Vector(0, 1):left_multiply(Matrix(2, 2, Degrees(45):repeat(4))
  :apply_at(1, |x| -> x:cos()) -- cos(x)
  :apply_at(2, |x| -> x:sin():negate()) -- -sin(x)
  :apply_at(3, |x| -> x:sin()) -- sin(x)
  :apply_at(4, |x| -> x:cos()) -- cos(x)
;
```

---

# FAQs

## How do I install this?

Copy the `functiona.lua` file into your project, for example in `dependencies/functional.lua`, then

```
local fl = require "dependencies.functional"
local vector = fl.Vector(1, 2, 3)
```

Or if you'd like to not have to write `fl` every time, call `install` on the module

```
require("dependencies.functional"):install()
local vector = Vector(1, 2, 3) -- now in global namespace
```

## Why would I use this?

It's moderately funny to convert a 200 line script into an unreadable one-liner that chains 67 functions. 
Also sometimes people are born functional, they can't help it and we shouldn't encourage Haskell use in cases like that.

## Is it fast?

It's like 25% slower than optimally written LuaJIT code, but it's probably faster than your stock metatable-abusing class-based vector library.

# License

Unlicensed. Do whatever.
