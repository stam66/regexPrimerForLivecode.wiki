## matchText()
`matchText(<string>, <regularExpression> [, <foundTextVarsList>])`

This is a weird but useful LiveCode function. 
Weird because it doesn’t returns the matches, it returns a boolean indicating if the search was successful. 

To access matched strings, you use the optional `foundTextVarsList`.  
This is a (comma-separated) list of variable names, each of which will correspond to each capture group `(…)` with the matched text.

**Note: **regex by default is case sensitive (can be changed by adding `?i` to the start of the regex to make it case-insensitive. And Of course, any regex tokens that are part of the string to replace need to be escaped with a backslash. Also, contrary to what the Dictionary suggests, if using strict compilation you need to declare the variables listed in the _foundTextVarsList_ block


##### Example 
(Taken from the dictionary)
`matchText(phoneNumber,"([0-9]+)-([0-9]+-[0-9]+)",areaCode,phone)`

**phoneNumber** is a string that contains the formatted telephone number, in which groups of numbers are separated by hyphens and the first such group is the area code. We want to capture the area code and the actual number (which also contains a hyphen) into corresponding variables, so we need two capturing groups.

The first capture group is `([0-9]+)`.  The match within this group evaluates to “1 or more digits between 0 and 9 and will match the area code

The hyphen between the first and second capture groups is not within a capture group (parentheses) and will be ignored.

The second capture group is `([0-9]+-[0-9]+)` which will match 1 of more numbers then a hyphen and then again 1 or more numbers, corresponding to the actual phone number.

Of course such as simple filter can be done with LiveCode by setting the itemDelimiter to “-“, putting items items 1 and 2 to -1 into two variables and then checking that variable 1 is only digits and that variable 2 has only numbers and 1 hyphen between them. But that becomes immediate a  lengthy, multi-line handler  to do what regex does in 1 line.