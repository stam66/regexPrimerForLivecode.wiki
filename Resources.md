## Resources

The easiest way to write regex is to use an IDE that provides real-time feedback on the pattern matching can support the developer. This isn’t directly possible within LiveCode but there are websites that provide these functions.

While regex is fairly universal between languages there a few ‘flavours’ that can differ in small number of features. LiveCode implements a PCRE-compatible library, which is mostly standard but for example there is a notable difference with JavaScript regex, which has a ‘global mode’ that PCRE does not implement. 

The` /g`  global mode flag modifier returns _all_ matches, but this is not possible in LiveCode which is based on PCRE reject,  which will always only return the first match only. As this is part of javascript, it affects pretty much all sites listed below. To implement in LiveCode a workaround is needed combining LiveCodeScript and regex.

The regex web-based IDE I use and ***strongly*** recommend is [https://regex101.com/](https://regex101.com/).  
This free site provides a quick regex reference, realtime feedback for matches and captured groups, explanation of each token in the regex expression both in narrative text and by hovering over each car, a regex debugger, caters for multiple regex flavours and allows storing your regexes under your account.

There are many tutorials online, but many of them are complex and lengthy. Some of the more digestible ones:  
[https://regexone.com/](https://regexone.com/)  
[https://regexlearn.com/](https://regexlearn.com/)  
[https://coderpad.io/blog/development/the-complete-guide-to-regular-expressions-regex/](https://coderpad.io/blog/development/the-complete-guide-to-regular-expressions-regex/)

