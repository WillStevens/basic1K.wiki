This page explains the techniques that I used to fit the program into 1K.

## Token lookup

TokenList is a data structure used to lookup strings (keywords and operators) and return a single byte token value associated with the string. In ASCII bit 7 is unused, so this is used to mark the end of the string. The single byte token associated with a string immediately precedes the string in TokenList to make it easy to lookup the token string when LIST runs. The token value is the low byte of the address of the subroutine that implements the command or operator.

## Order of subroutines

Operator precedence depends on defining an order for operators. This order is defined by placing the operator subroutines in that order, so that token values can be used for operator precedence.

## Using RST for subroutines

The 8080 has 8 single byte RST instructions that call 8 8-byte subroutines in the first 64 bytes of the memory space. By placing frequently used subroutines in this area, 2 bytes can be saved per subroutine call.

## Sharing fragments of code

Whenever two sections of code have more than a few bytes of code in common, the common section is either put into a subroutine, or if the part in common is at the end, one section of code jumps to the end of another.

Sometimes code can be arranged so that execution falls through from one section to another, avoiding a jump. 

One section of code that relies heavily on this is the operator subroutines - all 8 of the arithmetic and comparison operators except for * and / fit in just 21 bytes plus two 8-byte subroutines that these operators share with several other sections of code.

## Skipping code using MVI and LXI

Jumping over one byte of code can be done using MVI, CPI or any other instruction that fetches a second byte, provided that the instruction will execute harmlessly without interfering with the program. Similarly LXI can be used to skip 2 bytes.

Sometimes 3 byte instructions can be skipped using LXI if the last byte of the instruction is a harmless opcode. For example, jumps to page zero have 0 as the last byte of the instruction, and this is the opcode for NOP.

## Compare and jump to same page

Subroutines can access constant parameters that follow the subroutine call using XTHL to get the address immediately after the call instruction. This is used by the CompareJump subroutine to fetch a constant value to compare A with, and a single byte in-page address to jump to if equal. This subroutine is placed at an RST location, so a 3-byte sequence can be used in place of the 5-byte CPI JZ combination.

## Error codes

When BASIC 1K encounters an error it calls the “Error” subroutine, which displays a two character code starting with E. The second character (A-P) is based on the lowest nibble of the calling address. The meaning of each error code is therefore not known until after coding is complete for a release. Error codes may overlap - if this is a problem then there are a couple of remedies - shuffle code around to avoid the clash, or replace a call to error with a jump, so that what’s on the stack (used for the error code) will change.

## Deleting and inserting lines

A memory rotate subroutine (MemoryRotate) is used for both of these operations: this subroutine permutes the contents of a block of memory by rotating it by k bytes, so it can be used to shift memory down for deletion, or rotate a new line into the right location between 2 other lines. This subroutine is 39 bytes long. Set up is required for deletion (28 bytes) and insertion (32 bytes).