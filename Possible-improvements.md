# Possible improvements to BASIC 1K

## Parsing during entry

Currently BASIC 1K parses lines after they have been entered. This requires a 64 byte input buffer for storing the line prior to parsing. Instead, lines could be parsed as they are entered character-by-character, removing the need for an input buffer. Whether this can be done without an increase in code size is not clear.

## Relocate operator stack

If the operator stack were placed after PROG_PARSE_PTR then it would not have any size
limit other than that imposed by available RAM, whereas at the moment it must not exceed 64 bytes (space shared with the input buffer).

## Syntax checking at entry

Currently syntax checking happens during execution, which reduces performance a little. If this were done immediately after a line was entered, it would speed up execution, but might take up more code space.