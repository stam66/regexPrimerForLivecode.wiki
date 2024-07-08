### replaceText()

This is a great LiveCode function that takes a string to search, a regex, a string to replaced matches with, and returns the string with the text replaced if matched.

`replaceText(<stringToChange>, <matchExpression>, <replacementString>)`

**Note:** regex by default is case sensitive (can be changed by adding `?i` to the start of the regex to make it case-insensitive. And Of course, any regex tokens that are part of the string to replace need to be escaped with a backslash (for example `\$` instead of `$`).