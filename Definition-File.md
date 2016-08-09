```
.align 8

load r1, {value: _ <= 0xff} -> 8'0x11 value[7:0]
load r2, {value: _ <= 0xff} -> 8'0x12 value[7:0]
load r3, {value: _ <= 0xff} -> 8'0x13 value[7:0]
add  r1, r2                 -> 8'0x21
sub  r3, {value: _ <= 0xff} -> 8'0x33 value[7:0]
jnz  {address: _ <= 0xffff} -> 8'0x40 address[15:0]
ret                         -> 8'0x50
```

## Directives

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

## Rules

Then comes a list of instruction-matching rules, one per line.  
The assembler will read a source-code file line by line, selecting the first
rule in the definition that matches, and outputting its binary representation.  
A rule is written as ```pattern -> production```.

### Rule Pattern

The *pattern* defines whether a rule will match.  
It is a sequence of either tokens or parameters, separated by a space.  
- A *token* is any alphanumeric identifier or punctuation and only
exact matches will be accepted during assembly. This is useful for
instruction names and disambiguating punctuation.  
For example, ```add``` or ```#```.
- A *parameter* indicates that a variable expression will be accepted
at that spot during assembly. It is written as ```{param_name}```.  
    - There can be an optional constraint after the
      parameter name, like ```{param_name: constraint}```. In this case,
      the rule will only match if the expression satisfies the
      constraint. Use an underscore as the expression value inside
      the constraint, like ```{param_name: _ <= 0xff}```.
    - If the given expression cannot be resolved on the first pass, such as
      when using a label that will only be defined later, the rule is
      selected regardless of constraint, and it is only used to verify
      the argument on the second pass. This can be avoided by placing an
      exclamation mark after the parameter name, like ```{param_name!}```
      or ```{param_name! : _ <= 0xff}```. Parameters with an
      exclamation mark will only match if the expression can be
      resolved on the first pass. This is useful to create a list of similar
      instructions differing only in parameter constraints, for the
      purpose of selecting, for example, the instruction with smallest
      output size (see [Cascading Example](#cascading-example)).

### Rule Production

The *production* is a sequence of bits that will be output. It is
written as a sequence of expressions separated by a space.  
It must have a fixed bit width.
- For number literals (useful for opcodes), use explicitly-sized literals:
a bit width, followed by a single quote, followed by the value (e.g. ```8'0x05```).
- For arguments or operations, use a bit slice (e.g. ```param_name[15:0]``` or ```(1 + 2)[7:0]```).  
A bit slice defines the leftmost and the rightmost 0-based bit index of the original value
that will pass through, counting from the least significant bit.
The indices are inclusive, so ```[7:0]``` will extract the lower 8 bits from the value.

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
```branch {a: _ <= 0xfd} -> 8'0x99 (a + 2)[7:0]``` | ```branch 0x12``` | ```0x99 0x14```

# Cascading Example

In the following example, the assembler will select the instruction
with the smallest output size that can handle the given argument.
If the argument cannot be resolved on the first pass, the last instruction
will be selected regardless.

```
.align 8

mov a, {value!: _ <=     0xff} -> 8'0x10 value[ 7:0]
mov a, {value!: _ <=   0xffff} -> 8'0x11 value[15:0]
mov a, {value : _ <= 0xffffff} -> 8'0x12 value[23:0]
```

# Full Examples

```
.align 8

ld  r1, {value!: _ <=     0xff}                   -> 8'0x10 value[ 7:0]
ld  r1, {value!: _ <=   0xffff}                   -> 8'0x11 value[15:0]
ld  r1, {value : _ <= 0xffffff}                   -> 8'0x12 value[23:0]
add r1, {value : _ <=     0xff}                   -> 8'0x20 value[7:0]
add {address: _ <= 0xffffff}, {value : _ <= 0xff} -> 8'0x21 address[23:0] value[7:0]
inc r1                                            -> 8'0x30
jmp {address: _ <= 0xffffff}                      -> 8'0x40 address[23:0]
```

```
.align 3

lda #{value: _ <= 0b111}      -> 3'0b001 value[2:0]
ldx #{value: _ <= 0b111}      -> 3'0b010 value[2:0]
sta  {address: _ <= 0b111111} -> 3'0b011 address[5:0]
nop                           -> 3'0b110
halt                          -> 3'0b111
```