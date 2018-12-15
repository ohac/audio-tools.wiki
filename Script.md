# Script
## Opcodes
### Constants

#### Word: OP_0-OP_15, OP_16
* Opcode(ASCII): '0'-'f', 'x'
* Input: Nothing
* Output: 0-16

The number in the word name (0-16) is pushed onto the stack.

### Flow control

#### Word: OP_JMP 'J'
#### Word: OP_JZ 'Z'
#### Word: OP_JNZ 'N'
#### Word: OP_RETURN 'R'

### Stack

#### Word: OP_DUP '$'
#### Word: OP_TUCK 'T'
#### Word: OP_2DUP 'D'
#### Word: OP_3DUP 'C'
#### Word: OP_DROP '%'
#### Word: OP_SWAP '\\'
#### Word: OP_ROT '@'
#### Word: OP_PICK 'O'

### Bitwise logic

#### Word: OP_AND '&'
#### Word: OP_OR '|'
#### Word: OP_NOT '~'

### Arithmetic

#### Word: OP_ADD, SUB, MUL, DIV, MOD
* Opcode(ASCII): '+', '-', '*', '/', '.'
* Input: a b
* Output: out

a is added to b.

#### Word: OP_NEGATE
* Opcode(ASCII): '_'
* Input: in
* Output: out
TODO: The sign of the input is flipped.

#### Word: OP_ADD_10-80
* Opcode(ASCII): 'g'-'n'

#### Word: OP_LESSTHAN '<'
#### Word: OP_GREATERTHAN '>'
#### Word: OP_EQUAL '='

### Memory (ROM)
#### Word: OP_PARAM
* Opcode(ASCII): 'p'
* Input: in
* Output: out
inのアドレスからパラメータを読み出してoutに出力。

### Memory (RAM)
#### Word: OP_PEEK
#### Word: OP_POKE
