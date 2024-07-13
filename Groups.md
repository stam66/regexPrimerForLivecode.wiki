| Token  | Meaning                                     |
| ------ | ------------------------------------------- |
| ( )    | Group (group / capture)                     |
| (?: )  | Non-capturing group                         |
| (?# )  | Comment                                     |
| (?\| )  | Reset duplicate subgroup ID                 |
| (\# )  | Reference a capture group (# is an integer) |
| (?\> ) | Atomic group                                |


- `( )` Captures part of the full match to be later referred to by ID within the regex or the matches array. IDs start at 1. 
Capturing groups is essential in LiveCode, as these are used to populate optional variables in the [matchText()](matchText()) function.
  - Each group can be referred to again within the regex statement by its ID.
  - For example: the first capturing group can be referred to as `(\1)`, the second with `(\2)`, etc, if reused in the regex. For example `(Nothing).*(\1)` captures both occurrences of "Nothing" in the text "Nothing else matches.Nothing."

- `(| )` If a capturing group contains capturing subgroups itself the ID will increment for each. `(| )` prevents this so the ID is only incremented for the parent capture group, eg `(?|(candy)|(kiss)|(berry))` increments the ID by 1 instead of 4.

- `(?# )` Any text appearing in this group is ignored in the regex. Another option is enabling the x flag to allow `# comments` but it will also cause the regex engine to ignore space characters.


