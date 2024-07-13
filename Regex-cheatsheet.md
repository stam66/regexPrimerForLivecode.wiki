## A cheatsheet of regex tokens
#### [Characters](Character-classes)
| Token   | Meaning                                               |
| ------- | ----------------------------------------------------- |
| [abc]   | Set of characters to include in match                 |
| [^abc]  | Set of characters to exclude from match               |
| [a-z]   | Range of lower case letters                           |
| [A-Z]   | Range of upper case letters                           |
| [a-zA-Z]| Any upper or lower case letter                        |
| [0-9]   | Range of digits                                       |
| .       | Any char (except \n, unless flag set)                |
| \|     | OR                                    |
| \w     | An alphanumeric character (includes “\_”)             |
| \\W     | A non-alphanumeric char (eg !/\\\*+)                  |
| \\d     | A digit (0 - 9)                                       |
| \\D     | A non-digit char                                      |


#### [Whitespace](Character-classes#Whitespace)
| Token   | Meaning                                               |
| ------- | ----------------------------------------------------- |
| \\s     | Any whitespace char (space, tab etc)                    |
| \\S     | A non-whitespace char (anything BUT a space, tab etc) |
| \\n     | New line (LF)                                         |
| \\r     | Carriage Return (CR)                                  |
| \\R     | Any line ending (CRLF/LF/any)                         |
| \\t     | Tab                                                   |

#### [Groups](Groups)
| Token  | Meaning                                     |
| ------ | ------------------------------------------- |
| ( )    | Group (group / capture)                     |
| (?: )  | Non-capturing group                         |
| (?# )  | Comment                                     |
| (?\| ) | Reset duplicate subgroup ID                |
| (\\# ) | Reference a capture group (# is an integer) |
| (?'name') | A group referenced by name. 'name' = `\k` |
| (?\> ) | Atomic group                                |

#### [Repetions](Repetitions)
| Token | Meaning                                                   |
| ----- | --------------------------------------------------------- |
| \*    | 0 or more of the previous char                            |
| +     | 1 or more of the previous char                            |
| ?     | Optional char (zero or 1 of the previous char)            |                         |
| {x}   | Repetition exactly x times: a{3} matches “aaa”            |
| {x,y} | Repetition between x and y times a{1,2} matches “a”, “aa” |
| {x,}  | Repetition of at least x times                            |

#### [Lookarounds](Lookarounds)
| Token       | Meaning             |
| ----------- | ------------------- |
| (?\<=  )    | Positive lookbehind |
| (?\<!    )  | Negative lookbehind |
| (?=     )   | Positive lookahead  |
| (?!       ) | Negative lookahead  |

#### Anchors
| Token | Meaning                 |
| ----- | ----------------------- |
| ^     | Start of line or string [see Flags](Flags#Multiline-m) |
| $     | End of line or string   [see Flags](Flags#Multiline-m)|
| b     | Word boundary           |
| B     | Not word boundary       |

#### [Flags / modifiers](Flags)

| Token | Meaning                                              |
| ----- | ---------------------------------------------------- |
| m     | Multiline mode `(?m)` affects `^` and `$`            |
| s     | Singleline mode `(?s)` affects `.`                   |
| i     | Case insensitive mode `(?i)` affects string literals |
| x     | eXtended mode `(?x)` ignores white space in regex    |
| -U    | Ungreedy mode `(?-U)`                                |