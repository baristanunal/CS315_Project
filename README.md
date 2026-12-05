# BAM: a programming language for IoT devices

**BAM** is a small imperative language designed for programming IoT devices. We wrote its grammar in BNF and built a lexer and parser for it with **Lex** and **Yacc**. The parser accepts valid BAM programs and reports the line of any syntax error.

Group project (team 09) for **CS 315 Programming Languages**, Bilkent University, Fall 2022.
📄 [Report: BNF grammar, token descriptions and design choices](CS315f22_team09_Report.pdf)

## Language features

- Primitive types `int`, `float`, `string`, `char`, `boolean`, constants and identifiers
- `if`/`else`, `while` and `for` loops, functions with return values, comments
- IoT primitives: sensor instances (`$1`), connections (`@name`), URLs (`#host/path`), switches and timers
- Input and output statements

## Repository

```
src/
├── CS315f22_team09.l           # Lex specification (tokens)
├── CS315f22_team09.y           # Yacc grammar
├── Makefile
├── CS315f22_team09.txt         # example program with 3 intentional syntax errors (lines 34, 69, 124)
└── CS315f22_team09_valid.txt   # the same program without errors
CS315f22_team09_Report.pdf
```

## Running

Requires `lex`/`flex`, `yacc`/`bison` and a C compiler.

```bash
cd src
make
./parser < CS315f22_team09_valid.txt   # Input program is valid.
./parser < CS315f22_team09.txt         # Syntax error on line 34 ! ...
```

The fix for each intentional error is given in a comment just below the faulty line.

## Team

Barış Tan Ünal, Ahmet Şahin, Mert Ünlü
