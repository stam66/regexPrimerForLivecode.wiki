Regex is useful but unintuitive for the uninitiated. Even those who are familiar with it have to keep looking up stuff, and sure the expression does actually match correctly and does not include false positives. And if malfunctioning, it needs debugging.

This isn’t directly possible within LiveCode but there are websites that provide functions like this.

The one I use and strongly recommend is [https://regex101.com/](https://regex101.com/)  
This is a great free site that allows you to test your regular expressions and show both the full matches and groups captured. It has great debugging features for regex. Hovering of each char in the regex shows a popover with its explanation and includes quick reference. 
In short I can’t recommend this site enough.

While regex is fairly universal between languages there are many ‘dialects’ that can differ in small number of features. LiveCode implements a PCRE-compatible library, which is mostly standard but for example there are small differences with JavaScript, which has a ‘global mode’ which PCRE does not. The `/g` or `(?g)` global mode flag modifier returns _all_ matches instead of just the first, but this is not possible in LiveCode as it’s based on PCRE which will always only return the first match).

There are many tutorials online, but many of them are complex and lengthy. Some of the more digestible ones:   
[https://regexone.com/](https://regexone.com/)  
[https://regexlearn.com/](https://regexlearn.com/) (note: javascript, so anything that uses the `/g` flag won’t work in LC)  
[https://coderpad.io/blog/development/the-complete-guide-to-regular-expressions-regex/](https://coderpad.io/blog/development/the-complete-guide-to-regular-expressions-regex/)  
  
A more in-depth but fairly indigestible tutorial can be found here: https://www.regular-expressions.info/tutorial.html

But lets start [getting into regex](Getting-into-regex)
