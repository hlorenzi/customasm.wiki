The file starts with a list of configuration directives, one per line.
The possible directives are:

- ```.align <bit_num>```  
Sets the multiplier for addresses in the assembly language.  
For example, if ```.align 8```, then the address 0x100 actually
refers to bit number 0x800 in the output bit-string.
This is usually the case for processors with 8-bit bytes. 
Also, this is the bit alignment all rule productions must satisfy,
i.e. all instruction boundaries must respect this alignment.
So, if ```.align 8```, valid instruction sizes are 8, 16, 24, and so on.

- ```.address <bit_num>```  
Sets the maximum size for any address in the assembly language.  
This is used to select a fitting instruction when it references a
label that has not been defined up to that point, as the assembler
will assume this will be the final size.

---

Then comes a list of instruction-matching rules, one per line. The assembler will
select the first rule that matches the source-code instruction,
according to the *pattern*, and output the bits defined by the *production*.

```
<rule> ::= <pattern> "->" <production>
<pattern> ::= (<token> | <parameter>)+
<token> ::= <identifier> | <punctuation>
<parameter> ::= "{" <name> ":" <type> "}"
<production> ::= <expression>+
<literal> ::= <bit_num> "'" <value>
```

The *pattern* is a sequence of either tokens or parameters.  
- A *token* is any alphanumeric identifier or punctuation and matches
its exact representation in the source-code.  
- A *parameter* takes a variable expression in the source-code and passes its evaluated value
to the *production*.  
The type of a *parameter* can currently only be of format ```uX``` where X is any bit size. The
evaluated value must fit into this size for the rule to be a match.

The *production* is a sequence of expressions. Currently, an expression may contain:
- A literal, which is a bit string of explicit size that is copied verbatim to the output.
It is commonly used for opcodes. It is specified as a bit size, a single quote, and the value.
For example, ```16'255``` specifies a value of 16 bits with the value 0x00ff.
- An argument, which is the name of a pattern parameter. Its evaluated value is copied to the output.
A bit slice must be specified after the name, to make explicit the number of bits copied to the output.
See below for examples.

# Notes
- Since the assembler will select the first rule with a matching pattern, if you'd like to have
multiple instructions with the same name differing only in parameter size, you should list them
in order of parameter size, from smallest to largest.

# Rule Examples

With ```.align 8```:

Rule | Used as | Output
-----|---------|--------
```load {a: u8} -> 8'0x55 a[7:0]``` | ```load 0xff``` | ```0x55 0xff```
```load #{a: u8} -> 8'0x55 a[7:0]``` | ```load #0xff``` | ```0x55 0xff```
```mov {a: u8} -> 8'0x77 a[7:0]``` | ```mov 0xff``` | ```0x77 0xff```
```mov {a: u8} -> 8'0x77 a[15:0]``` | ```mov 0xff``` | ```0x77 0x00 0xff```
```mov {a: u16} -> 8'0x77 a[15:0]``` | ```mov 0x1234``` | ```0x77 0x12 0x34```
```mov {a: u16} -> 8'0x77 a[15:8]``` | ```mov 0x1234``` | ```0x77 0x12```
```mov {a: u16} -> 8'0x77 a[15:8] a[7:0]``` | ```mov 0x1234``` | ```0x77 0x12 0x34```
```mov {a: u16} -> 8'0x77 a[7:0] a[15:8]``` | ```mov 0x1234``` | ```0x77 0x34 0x12```

# Full Examples

```
.align 8
.address 32

load r1, {value: u8}  -> 8'0x10 value[7:0]
load r2, {value: u8}  -> 8'0x11 value[7:0]
load r2, {value: u16} -> 8'0x12 value[7:0] value[15:8]
add  r1, {value: u8}  -> 8'0x20 value[7:0]
inc  r1               -> 8'0x30
jump {address: u32}   -> 8'0x40 address[31:0]
```

```
.align 3
.address 6

lda #{value: u3}   -> 3'0b001 value[2:0]
ldx #{value: u3}   -> 3'0b010 value[2:0]
sta  {address: u6} -> 3'0b011 address[5:0]
nop                -> 3'0b110
halt               -> 3'0b111
```