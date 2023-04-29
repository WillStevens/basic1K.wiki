This page explains the techniques that I used for fitting the program into 1K.

## Token lookup

TokenList is a data structure used to lookup strings (keywords and operators) and return a single byte token value associated with the string. In ASCII bit 7 is unused, so this is used to mark the end of the string. The single byte token associated with a string immediately precedes the string in TokenList to make it easy to lookup the token string when LIST runs. The token value is the low byte of the address of the subroutine that implements the command or operator.

## Order of subroutines

Operator precedence depends on defining an order for operators. This order is defined by placing the operator subroutines in that order, so that token values can be used for operator precedence.

## Using RST for subroutines

The 8080 has 8 single byte RST instructions that call 8 8-byte subroutines in the first 64 bytes of the memory space. By placing frequently used subroutines in this area, 2 bytes can be saved per subroutine call.

## Sharing fragments of code

## Skipping code using MVI and LXI

Jumping over one byte of code can be done using MVI, CPI or any other instruction that fetches a second byte, provided that the instruction will execute harmlessly without interfering with the program. Similarly LXI can be used to skip 2 bytes. In one place I have used LXI to skip a 3-byte jump by making sure that the low byte of the jump address corresponds to a harmless instruction. This is difficult to guarantee, but can be done practically if the jump target is set to a fixed address at the start or end of memory space so that it doesn’t move around during development, and if care is taken if it ever needs to be moved. Usually there are quite a few harmless instructions to choose from. This technique is used for OutputString at address 3F7. F7 is the opcode for RST 6, which is the NegateDE subroutine. Since DE is not used by any callers of OutputString it is harmless.

## Compare and jump to same page

Subroutines can access constant parameters that follow the subroutine call using XTHL to get the address immediately after the call instruction. This is used by the CompareJump subroutine to fetch a constant value to compare A with, and a single byte in-page address to jump to if equal. This subroutine is placed at an RST location, so a 3-byte sequence can be used in place of the 5-byte CPI JZ combination.