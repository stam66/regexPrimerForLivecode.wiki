## Getting into regexm
Everything in regex is just a char - except for some chars that have special meaning: [metacharacters](#metacharacters "Metacharacters").
A regex pattern to match can just be a string literal  but will usually will consist mostly of the metacharacters.

Metacharacters provide a way to abstract characters within the regex to describe characters to include or exclude, or boundaries to match within. Other metacharacters can [change default some regex behaviour,](#) define capture and non-capture groups and “lookarounds” that check for the patterns before and after the text we’re attempting to match. 

[List of Metacharacters](#)  
[Cheatsheet for common regex metacharacters by group](#)  

It is valid to just enter a string literal to search for, eg if searching for the string “abcde" within a text, the regex could just be `abcde`.

To utilise regex’s strength of describing a specific pattern to match, we recreate the pattern using as many metacharacters as possible so that it is generalisable within the desired constraints. It is often a stepwise process to ensure that the pattern is actually matched and that there are no false positives.

**Example:**
Take a serial number format in the form of _61-affde_.  
This is two digits followed by a hyphen, followed by 5 lower case chars. By describing this we can find any serial number that follows this format.  
The corresponding regex could be: `(\d\d-[a-z]{5})`, where
1. char 1 is any digit between 0 and 9 `\d`
2. char 2 is any digit between 0 and 9 `\d`
3. char 3 is a hyphen `-`
4. the next 5 chars `{5}` are any lower case letter between a and z `[a-z]{5}`
5. The whole match is within parentheses `( )` to make this is a capture group


### [Metacharacters](#metacharacters "Metacharacters")
These can be non-letter chars, such as `. + \/ (\[])`. If the pattern searched for includes one of these tokens it is escaped with a slash. For example, if the match should contain a period `.` , the query would note this as `\.`., because `.` is the regex wildcard for  “any char”, whereas `\.` is the string literal for period. 

Letters are also used as tokens, escaped with a backslash. In general, lower case letters signify inclusion, whereas upper case letters signify exclusion.  
For example `\d` signifies any char that _is_ a digit, whereas `\D` signifies any char that _is not_ a digit.  

A specific char can be in a range of chars. Ranges are defined by square brackets [ ] - to exclude a range prefix it with ^ , eg `[^abcde]` which is regex for any char _except_ a, b, c, d or e.  

Within a match, multiple matches can be identified if desired. In the regex query, the sub-matches are surrounded by parentheses ( ) - these are called _capturing groups_. Capturing groups are essential for the matchText( ) function in LiveCode.  

Typically a regular expression will be mostly tokens, sometimes with fragments of strings, with 1 or more capturing groups. A non-capturing group `(?: )` functions the same way but doesn't register as a match and is useful for identifying for patterns at the start and end the actual text being searched for.  [Lookarounds](#) are used to describe string literals (not patterns) that appear before and/or after the string we are trying to match.

[List of Metacharacters](#)  
[Cheatsheet for common regex metacharacters by group](#)  