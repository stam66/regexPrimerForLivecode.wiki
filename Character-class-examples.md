[< back to Character classes](Character-classes)

In the examples below, the source text to match regex to is block-quoted.  
> This is a source text to make matches in  
> intended matches are in **bold** type

---
### String literals
> **abc**  
> **abc**de  
> xyz**abc**def  

to match the string "abc" the regex will simply be `abc`

---
### Any digit (0-9) `\d` 
> abc**123**xyz  
> define "**123**"  
> var g = **123**;  

To match all 3 digits the regex could be `123` for the specific numbers or more generally coudld be `\d+`  
using `\d` means any digit (between 0 and 9). the `+` operator means "1 or more". This way we can match a sequence of numbers without knowing beforehand which numbers.

---
### The wildcard `.`
> **cat**.  
> **896**.  
> **?=+**.   

> abc1

The `.` metacharacter matches any char except newline `\n` by default. To refer this char as a string it needs to be escaped with a backslash `\.`

The simlest regex to match the top 3 phrases but not the 4th is `...\.`
This means the pattern should match a string where the first 3 chars are not `\n` and the 4th char is a "." (which stops the last string from matching).

> readme.md  
> **document.pdf**  
> image.png  
> music.mp4  
> **manual.pdf**  

To match PDF file names the regex would be `.+\.pdf` which is regex for 1 or more chars, followed by a "." followed by "pdf".
Note that by default regex is case-sensitive, so "Music.PDF" won't match. You can make regex case insensitive by prefixing the expression with the flag `(?i)` (see [Flags](Flags), or you can match 1 of 2 options: `.+\.pdf|.+\.PDF` (the "OR" operator is the pipe `|`)

Note that with PCRE regex as in LiveCode, only the first match is returned - other flavours have a 'global match' mode which returns all matches. See [GlobalMatch workaround](GlobalMatch-workaround)

---
### Character sets `[ ]`
Character sets give an option of which specific chars may be considered for a match. 
> **bar ber bir bor bur**

To match all the words above the regex would be `b[aeiou]r`, in other words a "b" followed by any 1 of the following: a,e,i,o,u and followed by an "r".

----
### Negated character sets `[^ ]`
To exclude matches by 'banning' chars from a match put them in a `[^ ]` character set, which means any char except what's in this structure.
> **bar** ber **bir** bor **bur**

To match only "bar", "bir" and "bur" but not "ber" or "bor" the regex could be `b[^eo]r`, i.e. a "b" followed by any char _except_ for an "e" or and "o" and then followed by an "r"

---
### Letter range `[a-z]`
> abcd**efghijklmno**pqrstuvwxyz  
To match all letters between "e" and "o" inclusive the regex is `[e-o]`  
To match any letter *except* lowercase "e" through "o" : `[^e-o]`

--- 
### Number range `[0-9]`
> 0123456789  
The regex to match number 3 through 7 is `[3-7]`  
To match any digit *except* 3 through 7: `[^3-7]`

---
[< back to Character classes](Character-classes)