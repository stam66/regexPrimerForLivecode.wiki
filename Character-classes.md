#### Characters
| Token   | Meaning                                               |
| ------- | ----------------------------------------------------- |
| [abc]   | Set of characters to include in match                 |
| [^abc]  | Set of characters to exclude from match               |
| [a-z]   | Range of lower case letters                           |
| [A-Z]   | Range of upper case letters                           |
| [a-zA-Z]| Any upper or lower case letter                        |
| [0-9]   | Range of digits                                       |
| .       | Any char (except \n, unless flag set)                |
| \|     | OR                                    |
| \w     | An alphanumeric character (includes “\_”)             |
| \\W     | A non-alphanumeric char (eg !/\\\*+)                  |
| \\d     | A digit (0 - 9)                                       |
| \\D     | A non-digit char                                      |

Examples: [Character class examples](Character-class-examples)  

Pattern searches can restrict to a few letters, case, digits and so on. `[ ]` defines the valid options, `[^ ]` defines invalid options.  
A range is described with the metacharacter `-`.  
Cases sensitive by default.  

Notes  
- `.` is the "wildcard" sign which means "any char". By default this does not include newline `\n`. The singleLine `s` flag changes this so that `.` matches newLine as well.
- `[def]` is regex for "a char that is either d, e or f".  
- `[d-f]` is regex for "a char with the range of letters between (and including) d and f"
- `[^def]` is regex for "a char that is NOT d, e or f"
- `[A-Z]` is regex for "any uppercase char", `[a-zA-Z]` means "any upper or lower case char". Case sensitivity can be modified - see "Flags"
- `[3-8]` is regex for "a char that is a digit the the value 3,4,6,7 or 8". `[0-9]` is any digit, equivalent to `\d`
- `[a-zA-Z0-9]` is regex for any alphanumeric char, excluding `_`. 
- `\w` is a "word" char which is an alphanumeric char and the char "_", equivalent to `[a-zA-Z0-9_]`. 
- `\W` is a non-word-char, i.e. any char that isn't a `\w`.
- `a|x` is regex for "a char that is either 'a' or 'x'". i.e.: in the string "y or x, pick one!" `a|x` will match the "x".


#### Whitespace
| Token   | Meaning                                               |
| ------- | ----------------------------------------------------- |
| \\s     | Any whitespace char (space, tab etc)                    |
| \\S     | A non-whitespace char (anything BUT a space, tab etc) |
| \\n     | New line (LF)                                         |
| \\r     | Carriage Return (CR)                                  |
| \\R     | Any line ending (CRLF/LF/any)                         |
| \\t     | Tab                                                   |

Character class metacharacters are often followed by a repetition metachars (eg `*` for zero or more, `+` for 1 or more, see [Repetitions](Repetitions) for more detail.