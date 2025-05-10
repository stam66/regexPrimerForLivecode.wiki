Within LiveCode, a regex pattern is passed as a parameter to match and replace functions:
- [`matchText()`](matchText()) confirms a match is present and can return capture groups 
- [`replaceText()`](replaceText()) returns a string where a pattern has been replaced with a string literal
- [`matchChunk()`](matchChunk()) Returns the start and end offsets for matched patterns
- [`filter with(out) regex`](filter()) allows filtering a container with or without a regex pattern