### String literals
Source text:
> abc  
> abide  
> xyzabcdef  

to match the string "abc" the regex will simply be `abc`
the regex `abc` will match **abc**, **abc**de, xyz**abc**def


### `\d` Any digit (0-9)
Consider the 3 strings below. To match all 3 digits the regex could be `123` for the specific numbers or more generally coudld be `\d+`
> abc**123**xyz  
> define "**123**"  
> var g = **123**;  

using `\d` means any digit (between 0 and 9). the `+` operator means "1 or more". This way we can match a sequence of numbers without knowing beforehand which numbers.