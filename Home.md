Welcome to the regexPrimerForLivecode!

At first glance, a regex (regular expression) appears an incomprehensible collection of tokens and gobbledygook. Definitely not LiveCode-ish. Yet regex is incredibly useful and fast, and is practically universal across languages.

So what is regex? Simply, it is a text string that describes a match pattern in text. The pattern to match may simply be the string literal to search for, but this adds nothing to the built in LiveCode functions. Where regex shines is that it can define a pattern of text to find. This can be useful when wanting to find a serial number, formatted telephone numbers, emails and so on. It is also extremely useful in search for text where starting and ending anchors are known, but text between these can be anything.

Being able to search for a pattern is the clever bit, and to do this, regex uses combinations of string literals and tokens to define a pattern, regardless of the chars actually in the text. Not only that, but the same regex can both search for a pattern while excluding others and include multiple searches all within the same expression.

While there are a great many tokens that can be used, most of the time only a small subset is needed and knowing a few of these immediately adds immense value.

In LiveCode, regex is commonly used with the [matchText()](https://github.com/stam66/regexPrimerForLivecode/wiki/Home/_edit#) and [replaceText()](https://github.com/stam66/regexPrimerForLivecode/wiki/Home/_edit#) functions. LiveCode's API documentation in the Dictionary has these covered, but the mini-language of regex, not so much.  
  
### Sections
- [Resources](resources)
- [Getting into regex](getting-into-regex)
- [Metacharacters](Metacharacters)
- [Regex cheat sheet](Regex-cheet-sheet)
