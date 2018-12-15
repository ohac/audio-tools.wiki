# Script
## Opcodes
### Constants

#### Word: OP_0-OP_15, OP_16
* Opcode(ASCII): '0'-'f', 'x'
* Input: Nothing
* Output: 0-16

The number in the word name (0-16) is pushed onto the stack.

### Arithmetic

#### Word: OP_ADD, SUB, MUL, DIV, MOD
* Opcode(ASCII): '+', '-', '*', '/', '.'
* Input: a b
* Output: out

a is added to b.

### Others

#### Word: OP_NEGATE '_'
#### Word: OP_AND '&'
#### Word: OP_OR '|'
#### Word: OP_ADD_10 'g'
#### Word: OP_ADD_20 'h'
#### Word: OP_ADD_30 'i'
#### Word: OP_ADD_40 'j'
#### Word: OP_ADD_50 'k'
#### Word: OP_ADD_60 'l'
#### Word: OP_ADD_70 'm'
#### Word: OP_ADD_80 'n'
#### Word: OP_NOT '~'
#### Word: OP_LESSTHAN '<'
#### Word: OP_GREATERTHAN '>'
#### Word: OP_EQUAL '='
#### Word: OP_DUP '$'
#### Word: OP_TUCK 'T'
#### Word: OP_2DUP 'D'
#### Word: OP_3DUP 'C'
#### Word: OP_DROP '%'
#### Word: OP_SWAP '\\'
#### Word: OP_ROT '@'
#### Word: OP_PICK 'O'
#### Word: OP_JMP 'J'
#### Word: OP_JZ 'Z'
#### Word: OP_JNZ 'N'
#### Word: OP_RETURN 'R'
