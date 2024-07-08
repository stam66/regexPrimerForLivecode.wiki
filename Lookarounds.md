## Lookarounds

Regex implements a few different ways of identifying start- and end-anchors for strings. The idea being that if there is a known string that precedes or follows the string we’re looking for we can use these anchors to better match this string. Lookarounds are anchors that include or exclude string literals just before or after the string being searched for.

In regex the _start_ anchor is called a **lookbehind** and the _terminating_ anchor is called **lookahead**.  
These can either be _positive_ (i.e. the anchor we define is the string provided) or _negative_ (ie the anchor we define is anything _but_ the string provided).  
Lookbehinds are of the form `(?< )` with the \< followed by “=“ for positive and “!” for negative lookbehind.  
Lookaheads are of the form `(? )` with the “?”  Followed by “=“ for positive and “!” for negative lookahead.

A **positive lookbehind** identifies a pattern that is immediate preceded by the string literal and is denoted as `(?<= …)`
For example, if the price of a product is `£500` but we want to match the integers only: `(?<=£)\d+`  matches `500`. This means that we are looking to match 1 or more (`+`) digits (`\d`) immediately preceeded by “£” .

A **negative lookbehind** identifies a pattern that is **not** preceded by a string literal) and is denoted as `(?<!...)`
For example if we have a text `££500` and don’t want to match digits preceded by `££`: `(?<!££)\d+`
In other words we’re looking to match 1 or more digits that are **not** immediately preceded by “££”.

These can be combined. If we have a string `££500, £400` and only want to match the values with a single £:
`(?<!££)(?<=£)\d+`. This matches “400”.


**Lookaheads** are similar:  
**Positive lookahead:** `(?=…)`. **Example:** _Time: 3pm_. `\d+(?=pm)` matches “3” (1 or more digits followed immediately by “pm”)

**Negative lookahead** `(?!…)` **Example:** _7 July,  9am_. `\d+(?!am)` matches “7” (1 or more digits NOT followed immediately by “am”)