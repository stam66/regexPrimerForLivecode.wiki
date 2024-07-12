| Token | Meaning                                                   |
| ----- | --------------------------------------------------------- |
| \*    | 0 or more of the previous char                            |
| +     | 1 or more of the previous char                            |
| ?     | Optional char (zero or 1 of the previous char)            |                         |
| {x}   | Repetition exactly x times: a{3} matches “aaa”            |
| {x,y} | Repetition between x and y times a{1,2} matches “a”, “aa” |
| {x,}  | Repetition of at least x times                            |