## matchChunk()

`matchChunk(<string>, <regularExpression> \[, <positionVarsList>])`

Returns true if match(es) found, false if not.

To access the char numbers where the match starts and ends, you need to include the optional **positionVarsList**
This consists of an even number of existing variables, separated by commas - the first parameter of each couple contains the number of the first char and the 2nd the number of the last char 

[Modifiers](#) may be needed (eg case sensitivity)