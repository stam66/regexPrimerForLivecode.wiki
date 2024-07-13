| Token  | Meaning                                     |
| ------ | ------------------------------------------- |
| ( )    | Group (group / capture)                     |
| (?: )  | Non-capturing group                         |
| \\1    | Reference a group                           |
| (?\> ) | Atomic group                                |

`( )` Captures part of the full match to be later referred to by ID within the regex or the matches array. IDs start at 1. 
Capturing groups is essential in LiveCode, as these are used to populate optional variables in the [matchText()](matchText()) function