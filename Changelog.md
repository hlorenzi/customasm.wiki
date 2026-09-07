## v0.14.2 - 2026 Sep 7

- Fixes some use-cases of the `#bank` directive when combined with conditional compilation `#if`s.
- Adds the `logisim24`, `logisim32`, `logisim64`, and `relative-symbols` output formats ([#248](https://github.com/hlorenzi/customasm/pull/248) and [#249](https://github.com/hlorenzi/customasm/pull/249)).

## v0.14.1 - 2026 Apr 13

- Fixes a regression introduced with the previous version's new optimizations ([#246](https://github.com/hlorenzi/customasm/pull/246)).

## v0.14.0 - 2026 Apr 12

- Makes `--legacy=off` the default option, which makes all built-in names require a `$` prefix (such as `$le`, `$assert`, `$incbin`, and so on). `--legacy=on` can still be passed as an option if desired.
- Optimizes the assembly process's iterations, which speeds up many use-cases, especially regarding recursive `asm` blocks.
- Removes the type distinction for string literals, which are now interpreted as integers directly, enabling more ergonomic usage in expressions and comparisons.

## v0.13.13 - 2026 Jan 4

- Adds the `--legacy=off` command-line option, which makes all built-in names require a `$` prefix (such as `$le`, `$assert`, `$incbin`, and so on) to prepare for a possible future breaking-change. The default is `--legacy=on` for now, which keeps current behavior, and setting it `off` lets you opt in to the new behavior early ([#230](https://github.com/hlorenzi/customasm/pull/230)).
- Errors out if you try to declare new symbols with reserved built-in names.
- Optimizes variadic instruction matching ([#229](https://github.com/hlorenzi/customasm/pull/229)).
- Adds special parsing for literal integers in glued parameter positions in instructions ([#235](https://github.com/hlorenzi/customasm/pull/235)).
- Indicates if a binary or annotated output will be padded with zeroes ([#236](https://github.com/hlorenzi/customasm/pull/236)).
- Allows `:` in instruction patterns ([#234](https://github.com/hlorenzi/customasm/pull/234)).

## v0.13.12 - 2025 Oct 4

- Adds support for `struct{}` in expression contexts that make it possible to pass around compound values (see [the Wiki](https://github.com/hlorenzi/customasm/wiki/Expressions#struct-literals)).
- Adds the `bankof()` built-in function ([#225](https://github.com/hlorenzi/customasm/pull/225)).
- Makes double-quote usage optional in format options expecting strings, for convenience in shell environments. Useful for the `list` output format.
- Adds more options to the `annotated` output format. ([#227](https://github.com/hlorenzi/customasm/pull/227)).

## v0.13.11 - 2025 Jul 20

- Adds the `list` output format, which allows for greater customization options (see [usage help](https://github.com/hlorenzi/customasm/blob/main/src/usage_help.md#formats)).
- Removes the `vergen` build dependency.
- Adds standard files and an example for Game Boy support ([#222](https://github.com/hlorenzi/customasm/pull/222)).

## v0.13.10 - 2025 Apr 27

- Fixes `asm` blocks erroring out if using deferred constants/labels.

## v0.13.9 - 2025 Feb 17

- Adds the `sizeof()` built-in function.

## v0.13.8 - 2025 Feb 1

- Allows labels inside `asm` blocks ([#115](https://github.com/hlorenzi/customasm/issues/115)).
- Adds the `#assert` directive outside of expression contexts.
- Fixes the `intelhex` output format to not ignore output zeroes ([#210](https://github.com/hlorenzi/customasm/issues/210)).
- Fixes the `#align` directive to take into account the current bank's start address ([#213](https://github.com/hlorenzi/customasm/issues/213)).
- Improves the `#include` directive's relative file navigation algorithm ([#215](https://github.com/hlorenzi/customasm/issues/215)).
- Fixes empty subrule patterns not being recognized at the end of an instruction ([#216](https://github.com/hlorenzi/customasm/issues/216)).

## v0.13.7 - 2024 Jun 30

- Fixes a regression in the instruction matcher ([#204](https://github.com/hlorenzi/customasm/issues/204)).
- Improves the `intelhex` output format to ignore blank space. ([#206](https://github.com/hlorenzi/customasm/issues/206)).

## v0.13.6 - 2024 May 31

- Makes it so instruction arguments are parsed both with and without the "lookahead character" to increase flexibility and enable more instructions to parse without conflict. (See for example [#203](https://github.com/hlorenzi/customasm/issues/203))

## v0.13.5 - 2024 Jan 20

- Reimplements the token-walker lexical analyzer to allow tokens to be split and reinterpreted, mostly useful in `asm` blocks, when an argument is passed down "verbatim" to a sub-rule.
- Adds the `strlen()` function to get the UTF-8 byte count of a string.
- Adds optional range arguments to the `incbin()`, `inchexstr()`, and `incbinstr()` functions.
- Adds the `tcgame` output format, compatible with the "Turing Complete" game.
- Adds the `addr_unit` parameter to the `intelhex` output format.

## v0.13.4

- Fixes the optimized instruction matcher algorithm, used by default, which was incorrectly rejecting short instructions with "glued" parameters.

## v0.13.3

- Fixes a bad interaction between `#include` and `#once`, where the resulting AST would be incorrect.

## v0.13.2

- Fixes certain errors not being caught by the assembler, one related to ruledef-typed parameters, and another one to `asm` blocks.

## v0.13.1

- Adds the conditional compilation directives `#if`, `#elif`, and `#else`.
- Adds constant overwriting via the command-line with `-d`.
- Makes it possible again to reference constants in `#bankdef` arguments.

## v0.13.0

- A complete internal overhaul, this version enables speed-ups of up to 7x for big projects.
- You can now use alternative-style number literals anywhere, such as `%0110` for binary literals, and `$12abcd` for hexadecimal literals.
- You can specify multiple output formats for a single execution of the assembler, separated by `--`, such as `customasm main.asm -f binary -o main.bin -- -f symbols -o symbols.txt`.
- Some format options have been extended with parameters, such as `-f annotated,base:8,group:3`.
- You can now specify `--color=off` to disable colored output.
- ***Breaking change***: The usage of some directives has changed. `#bits` and `#labelalign` should now only appear inside a `#bankdef` definition. `#noemit on` should be replaced by something like `#const(noemit) x = 0` at each affected constant declaration.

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