### String literals
Source text:
> abc  
> abide  
> xyzabcdef  

to match the string "abc" the regex will simply be `abc`
the regex `abc` will match **abc**, **abc**de, xyz**abc**def


### `\d` Any digit (0-9)
Source text: 
> abc**123**xyz  
> define "**123**"  
> var g = **123**;  

To match all 3 digits the regex could be `123` for the specific numbers or more generally coudld be `\d+`  
using `\d` means any digit (between 0 and 9). the `+` operator means "1 or more". This way we can match a sequence of numbers without knowing beforehand which numbers.

### The wildcard `.`
Source text
> cat.  
> 896.  
> ?=+.   

> abc1

The `.` metacharacter matches any char except newline `\n` by default. To refer this char as a string it needs to be escaped with a backslash `\.`

The simlest regex to match the top 3 phrases but not the 4th is `...\.`
This means the pattern should match a string where the first 3 chars are not `\n` and the 4th char is a "." (which stops the last string from matching).

Source text:
> readme.md  
> document.pdf  
> image.png  
> music.mp4  
> manual.pdf  

To match PDF file names the regex would be `.+\.pdf` which is regex for 1 or more chars, followed by a "." followed by "PDF".
Note that with PCRE regex as in LiveCode, only the first match is returned - other flavours have a 'global match' mode which returns all matches. See [GlobalMatch workaround](https://github.com/stam66/regexPrimerForLivecode/wiki/Character-class-examples/GlobalMatch-workaround)