# Possible improvements to BASIC 1K

## Parsing during entry

Currently BASIC 1K parses lines after they have been entered. This requires a 64 byte input buffer for storing the line prior to parsing. Instead, lines could be parsed as they are entered character-by-character, removing the need for an input buffer. Whether this can be done with <= code size than the current parser is not clear.

## Relocate operator stack

If the operator stack were placed after PROG_PARSE_PTR then it would not have any size
limit other than that imposed by available RAM, whereas at the moment it must not exceed 64 bytes (space shared with the input buffer).
