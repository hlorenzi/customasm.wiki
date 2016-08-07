The file starts with a list of configuration directives, one per line.
The possible directives are:

- ```.align <bit_num>```  
Sets the multiplier for addresses in the assembly language.  
For example, if ```.align 8```, then the address 0x100 actually
refers to bit number 0x800 in the output bit-string.
This is usually the case for processors with 8-bit bytes. 
Also, this is the bit alignment all rule productions must satisfy,
i.e. all instruction boundaries must respect this alignment.
So, if ```.align 8```, valid instruction sizes are 8 bits, 16 bits, 24 bits, and so on.

---

Then comes a list of instruction-matching rules, one per line. The assembler will
select the first rule that matches the source-code instruction,
according to the *pattern*, and output the bits defined by the *production*.

```
<rule> ::= <pattern> "->" <production>
<pattern> ::= (<token> | <parameter>)+
<token> ::= <identifier> | <punctuation>
<parameter> ::= "{" <name> (":" <expression>)? "}"
<production> ::= <expression>+
```

The *pattern* is a sequence of either tokens or parameters.  
- A *token* is any alphanumeric identifier or punctuation and matches
its exact representation in the source-code.  
- A *parameter* takes a variable expression and can be used in
the production. A parameter takes an optional constraint expression,
that must be satisfied for the rule to match. Use a single underscore
as the variable name inside the constraint expression.
For example, ```{a: _ <= 0xff}``` will match any value of 8 bits or less.
If no constraint is specified, any value will be accepted. This must
be used if unresolved labels are to be used as an argument.

The *production* is a sequence of expressions that will be output.
It must have a fixed bit width.
- For number literals (useful for opcodes), use explicitly-sized literals:
a bit width, followed by a single quote, followed by the value (e.g. ```8'0x05```).
- For arguments or operations, use a bit slice (e.g. ```parameter[15:0]``` or ```(1 + 2)[7:0]```).

# Rule Examples

With ```.align 8```:

Rule | Used as | Output
-----|---------|--------
```load {a: _ <= 0xff} -> 8'0x55 a[7:0]``` | ```load 0xff``` | ```0x55 0xff```
```load #{a: _ <= 0xff} -> 8'0x55 a[7:0]``` | ```load #0xff``` | ```0x55 0xff```
```mov {a: _ <= 0xff} -> 8'0x77 a[7:0]``` | ```mov 0xff``` | ```0x77 0xff```
```mov {a: _ <= 0xff} -> 8'0x77 a[15:0]``` | ```mov 0xff``` | ```0x77 0x00 0xff```
```mov {a: _ <= 0xffff} -> 8'0x77 a[15:0]``` | ```mov 0x1234``` | ```0x77 0x12 0x34```
```mov {a: _ <= 0xffff} -> 8'0x77 a[15:8]``` | ```mov 0x1234``` | ```0x77 0x12```
```mov {a: _ <= 0xffff} -> 8'0x77 a[15:8] a[7:0]``` | ```mov 0x1234``` | ```0x77 0x12 0x34```
```mov {a: _ <= 0xffff} -> 8'0x77 a[7:0] a[15:8]``` | ```mov 0x1234``` | ```0x77 0x34 0x12```

# Full Examples

```
.align 8

load r1, {value: _ <= 0xff}   -> 8'0x10 value[7:0]
load r2, {value: _ <= 0xff}   -> 8'0x11 value[7:0]
load r2, {value: _ <= 0xffff} -> 8'0x12 value[7:0] value[15:8]
add  r1, {value: _ <= 0xff}   -> 8'0x20 value[7:0]
inc  r1                       -> 8'0x30
jump {address}                -> 8'0x40 address[31:0]
```

```
.align 3

lda #{value: _ <= 0b111}      -> 3'0b001 value[2:0]
ldx #{value: _ <= 0b111}      -> 3'0b010 value[2:0]
sta  {address: _ <= 0b111111} -> 3'0b011 address[5:0]
nop                           -> 3'0b110
halt                          -> 3'0b111
```