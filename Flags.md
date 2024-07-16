## Flags / Modifiers
| Token | Meaning                                              |
| ----- | ---------------------------------------------------- |
| m     | Multiline mode `(?m)` affects `^` and `$`            |
| s     | Singleline mode `(?s)` affects `.`                   |
| i     | Case insensitive mode `(?i)` affects string literals |
| x     | eXtended mode `(?x)` ignores white space in regex    |
| -U    | Ungreedy mode `(?-U)`                                |

Regex allows changing some flags to modify some default behaviours.  
  
Flags are typically set at the start of the regex expression with `(? )`, prepending the actual regex but can be used inline as well.
Multiple modifiers can be included, eg `(?msix)` 
Modifiers can be switched of the with the minus sign `-` : Anything to the right of this is switched off,  anything to the left is switched on. It is common that at least one of the modes will be set at the start of the regex expression.


#### Case insensitive `i`
By default, regex is case-sensitive, i.e. the expression will match only for the case specified
To match for any case (ie the lower case string literals match upper case string literals in source text) the modifier `(?i)` is prepended to the regex expression (the i means case **i**nsensitive).  
For example, `(?i)Sunday` will match “Sunday”, “sunday” or “sunDay”. Without this `Sunday` would only match "Sunday".
  
  
#### Multiline `m` 
The `(?m)` modifier changes the behaviour of the `^` and `$` metacharacters.
By default, regex considers a string a single entity, where `^` denotes the start of the it and `$` denotes the end of it, even if it spans multiple lines/line endings. 

For example, if the source string is:
> aaab  
> aaab  
> aaab  

Then the regex `b$` will *only* match the last char of the last line.

Using the `m` modifier changes this, so `^` and `$` applies to *every* line within the string. 
Therefore the regex `(?m)b$` will match the last char of *every line* in the above source string.
  
  
#### SingleLine `s`
Contrary to what the name suggests, this is not the opposite of  multiline above.  
Multiline affects the `^` and `$` notation where as singleline affects the `.` metacharacter.

By default `.` matches any character *except* a newline. So this will fail if the match you are attempting spans several line endings.

Setting the mode to `(?s)` makes `.` match newlines as well, so the match will span across line endings. Often both`m` and `s` are used together so that the match can span several lines but allows for identifying the start and end of each line: `(?ms)`
  
  
#### Extended `x`
By default including whitespace within the regex expression is interpreted as `\s` by the regex engine so if whitespace is included for readability it will make the match fail. Setting the flat `(?x)` changes that so any amount of white space can be included - however if white space (eg space or tab) needs to be detected in this mode, the equivalent metacharacters are needed within the expression, eg `\s` for a whitespace char or `\t` for a tab etc.
  
  
#### Ungreedy `-U`
By default, regex is “greedy”, meaning that it will match as many chars as possible within the expression. This changes the behavior of greedy operators (\*, +).
For example, in the source text  “aaaaaaaaaa”, the regex `a+` (one or more occurrences of ‘a’) will match `aaaaaaaaaa`. 

If made ungreedy: `(?-U)a+` regex will return the _minimum_ number of chars found, and in the above example will match only `a`, the first char found.
