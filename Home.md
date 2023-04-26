# Introduction to BASIC 1K

In the early days of the microcomputer era BASIC interpreters helped to make small computers usable. When memory prices were high, BASICs that had a small memory footprint were important. Some of the smallest are based on Tiny BASIC, conceived in 1975. Seeing the small size of some Tiny BASIC implementations (less than 2K), I was curious to know whether a BASIC interpreter can fit in 1K, and if so then how feature-rich can a 1K implementation be? I chose the Intel 8080 for this project partly because at the time of writing it will soon be the 50th anniversary of this CPU.

## Language features

BASIC 1K is based on Tiny BASIC. Programs can contain the following statements:

PRINT INPUT LET IF GOTO GOSUB RETURN END

Additionally, the following commands can be issued if not preceded by a line number:

RUN LIST NEW

Signed 16-bit integer arithmetic is supported, with no overflow detection. Operators are + - * /.

Comparison operators are = <> < > <= >=.

26 variables named A-Z are available.

Program editing features are minimal - lines can be deleted by typing the line number by itself. Entering a line with a number that already exists in the program will overwrite the line.
