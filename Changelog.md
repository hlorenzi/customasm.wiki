## v0.12.0

- ***Breaking change***: Whitespace is now respected within rule patterns.
- Adds the `decspace` and `hexspace` output formats.
- Removed the old sized-literal syntax with a standard quotation mark `'X`.
New code should use backquote slices ``` `X ```.

## v0.11.14

- Adds user-declared `#fn` functions. [Details here.](https://github.com/hlorenzi/customasm/wiki/Functions)

## v0.11.13

- Adds the `#once` directive. [Details here.](https://github.com/hlorenzi/customasm/wiki/Splitting-your-code-into-multiple-files-%E2%80%94-%23include%2C-%23once#the-once-directive)
- Adds string encoding conversion functions: `utf8()`, `ascii()`, `utf16be()`,
`utf16le()`, `utf32be()`, and `utf32le()`. [Details here.](https://github.com/hlorenzi/customasm/wiki/Expressions#predefined-functions)

## v0.11.9

- Makes it so the assembler will select the rule with the fewest amount of
output bits in the case of multiple matches.
- Adds the `mesen-mlb` symbol output format, for use with the Mesen NES emulator.

## v0.11.8

- Adds the built-in function `le()`, which reverses the bytes of an integer,
essentially performing little-endian encoding. It's important that the
argument be sized with a multiple of 8 bits. For example: `le(0x1234)`
or ```le(65000`16)```. [Details here.](https://github.com/hlorenzi/customasm/wiki/Expressions#predefined-functions)
- Makes it so assembly won't stop at the first resolve error, which allows
more errors to be caught in a single execution.