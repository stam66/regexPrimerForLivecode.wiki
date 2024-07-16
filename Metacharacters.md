## Metacharacters
In some cases, the meaning of metacharacters varies depending on modifiers that alter the default behaviours - see the [Flags](Flags).  
| Char | Meaning                                   | Comment                                |
| ---- | ----------------------------------------- | -------------------------------------- |
| \\   | Escape the next character                 | Always, except when escaped by another |
| ^    | Match beginning of string or line         | Outside a  [ ]                         |
| ^    | Negaties character set                    | Inside a [ ]                           |
| [ ]  | character list / class                   |                                        |
| .    | Match any char except newline             | Unless `(?s)` flag is set                |
| $    | End of string or line                     | Depending on if `(?m)` flat is set       |
| \|    | Or                                        |                                        |
| ( )  | Group values or capture group             | Not inside a [ ]                       |
| \*   | Matches preceding element 0 or more times | Greedy operator                        |
| +    | Matches preceding element 1 or more times | Greedy operator                        |
| ?    | Matches preceding element 0 or 1 times    |                                        |
| { }  | Replication                               |                                        |
| -    | Indicates a range                         |                                        |
| #  | comment                                   | if `(?x)` flag is set or within comment group|

`\` is always a meta-character.  The meta-characters listed below need to be escaped with a `\` if used to match text.
Other chars are meta-characters just _sometimes_, otherwise are considered string literals.

Metacharacters can be non-letter chars, such as `. + \/ (\[])`. If the pattern searched for includes one of these tokens it is escaped with a slash.  
For example, if the match should contain a period `.` , the query would note this as `\.`., because `.` is the regex wildcard for  “any char”, whereas `\.` is the string literal for period. 

Letters are also used as tokens, escaped with a backslash. In general, lower case letters signify inclusion, whereas upper case letters signify exclusion.  
For example `\d` signifies any char that _is_ a digit, whereas `\D` signifies any char that _is not_ a digit.  

A specific char can be in a range of chars. Ranges are defined by square brackets [ ] - to exclude a range prefix it with ^ , eg `[^abcde]` which is regex for any char _except_ a, b, c, d or e.  

Within a match, multiple matches can be identified if desired. In the regex query, the sub-matches are surrounded by parentheses ( ) - these are called _capturing groups_. Capturing groups are essential for the [matchText()](matchText()) and [matchChunk()](matchChunk()) functions in LiveCode.  

Typically a regular expression will be mostly tokens, sometimes with fragments of strings, with 1 or more capturing groups. A non-capturing group `(?: )` functions the same way but doesn't register as a match and is useful for identifying for patterns at the start and end the actual text being searched for.  [Lookarounds](#) are used to describe string literals (not patterns) that appear before and/or after the string we are trying to match.