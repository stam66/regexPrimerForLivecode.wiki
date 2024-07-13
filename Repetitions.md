| Token | Meaning                                                   |
| ----- | --------------------------------------------------------- |
| \*    | 0 or more of the previous char                            |
| +     | 1 or more of the previous char                            |
| ?     | Optional char (zero or 1 of the previous char)            |                         |
| {x}   | Repetition exactly x times: a{3} matches “aaa”            |
| {x,y} | Repetition between x and y times a{1,2} matches “a”, “aa” |
| {x,}  | Repetition of at least x times                            |

Examples:
- `(\w+)@` will match "someone@" and capture group will return "someone" in the phrase "someone@domain.com" (for the meaning of `\w` see the Characters section, for capturing groups see the Groups section). To use this within LiveCode:
```
put "someone@domain.com" into tEmail
if matchText(tEmail, "(\w+)@", tUserName) then 
   return tUsername // returns "someone"
end if
```
- `repetitions?` matches both "repetition" and "repetitions"
- `ma{1,4}n` matches "man", "maan", "maaan" and "maaaan"
- `Hello{1,}` matches both "Hello" as well as "Helloooooooooooo"