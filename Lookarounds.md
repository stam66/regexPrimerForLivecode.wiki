## Lookarounds

Regex implements a few different ways of identifying start- and end-anchors for strings. If there is a known string literal that precedes or follows the string we’re attempting to match lookarounds function as start- and/or end-tags for the match.

Lookarounds can either be  **lookbehind**, identifies a string literal preceding the intended match, or a**lookahead**which  describes the string literal that immediate follows the intended match.

Lookarounds can either be _positive, meaning the string literal used must be present,  or _negative_meaning the string literal used must _not be present.  
Lookbehinds are of the form `(?< )` with the \< followed by “=“ for positive and “!”  for negative.  
Lookaheads are of the form `(? )` with the “?”  Followed by “=“ for positive and “!” For negative lookahead.  

A **positive lookbehind** identifies a pattern that is immediate preceded by the string literal and is denoted as `(?<= )`  
For example, if the price of a product is `£500` but we want to match the integers only: `(?<=£)\d+`  matches `500`. This translates to:
-  1 or more (`+`)
-  digits (`\d`) 
-  immediately proceeded by “£” `(?<=£)`

A **negative lookbehind** identifies a pattern that is **not** preceded by a string literal) and is denoted as `(?<! )`
For example if we have a text `££500` and _don’t_ want to match digits preceded by `££`: `(?<!££)\d+`
This translates to
- 1 or more `+` 
- digit `\d` 
- that are **not** immediately preceded by “££”.

These can be combined. If we have a string `££500, £400` and only want to match the values with a single £:
`(?<!££)(?<=£)\d+`. This matches “400”.


***Lookaheads*** follow a similar pattern:  
**Positive lookahead:  **`(?= )`. 
 **Example: **_Time: 3pm_. `\d+(?=pm)` matches “3”  
This translates to
- 1 or more `+`
- digits `\d`
-  that are immediately followed by “pm” 

**Negative lookahead**`(?! )` ** Example: **_7 July,  9am_. `\d+(?!am)` matches “7” :  
- 1 or more `+`
-  digits `\d'
-  NOT followed immediately by “am”)