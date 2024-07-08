## Getting into regex
The string to search for may just be the string literal itself. You can just search for `abcde` and it will find occurrences of this specific string. But what if you wanted to search a text for serial numbers that have a pre-defined pattern even though the string will vary?  

For example, a serial number may be a string that starts with 2 digits followed by a hyphen and followed 5 lower case letters. In 'pure' LiveCode this would likely need nested loops at a lot of code because we're searching for a pattern rather than string literal.

The corresponding regex would be: `(\d\d-\[a-z]\{5})` So you don't have to search for a specific string, you can search for anything that matches this pattern Clever stuff…

### Operators (tokens)
Tokens can be non-letter chars, such as `. + \/ (\[])`. If the pattern searched for includes one of these tokens it is escaped with a slash. For example, if the match should contain a period `.` , the query would note this as `\.`., because `.` in regex mans “any char”, whereas `\.` is the string literal for period. 

Letters are also used as tokens, escaped with a backslash. By and large, a lower case letter signifies an inclusion, whereas upper case letters signify exclusion. For example `\d` signifies any char that is a digit, whereas `\D` signifies any char that is not a digit. 

Within a match, multiple matches can be identified if desired. In the regex query, the sub-matches are surrounded by parentheses () - these are called _capturing groups_. Capturing groups are essential for the matchText() function in LiveCode. 

A specific char can be in a range of chars. Ranges are defined by square brackets [] - to exclude a range prefix it with ^ .

So the serial number regex above (`(\d\d-\[a-z]\{5})`) will find any 8-char string where
- char 1 is any digit between 0 and 9 `\d`
- char 2 is any digit between 0 and 9 `\d`
- char 3 is a hyphen `-`
- the next 5 chars `\{5}` are any lower case letter between a and z `\[a-z]\{5}`

Typically a regular expression will be mostly tokens, sometimes with fragments of strings, with 1 or more capturing groups. A non-capturing group `(?: )` functions the same way but doesn't register as a match and is useful for identifying for patterns at the start and end the actual text being searched for.  

There are a lot of tokens that are not string literals. To understand them, first look at the [metacharacters](Metacharacters)