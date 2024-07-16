## Getting into regex
_Everything in regex is just a char._  
Some chars that have special meaning: [_metacharacters_](Metacharacters).  
Metacharacters can describe character classes, operators, boundaries or modify regex default behaviours.  
A regex pattern to match can just be a string literal, metacharacters, or any combination of the two.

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

Frequently matches will be made using a combination of string literals and metacharacters.
