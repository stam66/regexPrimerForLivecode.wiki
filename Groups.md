| Token  | Meaning                                     |
| ------ | ------------------------------------------- |
| ( )    | Group (group / capture)                     |
| (?: )  | Non-capturing group                         |
| (?# )  | Comment                                     |
| (?\| ) | Reset duplicate subgroup ID                |
| (\\# )** | Reference a capture group (# is an integer) |
| (?'name')** | A group referenced by name. 'name' = `\k` |
| (?\> ) | Atomic group                                |

##### ** NOT supported by LiveCode's implementation of PCRE regex  


- `( )` Captures part of the full match to be later referred to by ID within the regex or the matches array. IDs start at 1. 
Capturing groups is essential in LiveCode, as these are used to populate optional variables in the [matchText()](matchText()) function. Each group can be referred to again within the regex statement by its ID.

- `(?: )` Non-capturing groups match but do not capture and do not increment the ID.

- `(\#)` Refer to capturing group by the its ID. For example: the first capturing group can be referred to as `(\1)`, the second with `(\2)`, etc, if reused in the regex. For example `(Nothing).*(\1)` captures both occurrences of "Nothing" in the text "Nothing else matches.Nothing." ***NOT supported by LiveCode***  

- `(?'name'   )` creates a name reference for a capture group. The group can be referred to with `\k'name'`. In the above example `(?'test'Nothing).*(\k'test')` captures both instances of "Nothing". Synonym for `(?<name>   )` ***NOT supported by LiveCode***

- `(?| )` If a capturing group contains capturing subgroups itself the ID will increment for each. `(| )` prevents this so the ID is only incremented for the parent capture group, eg `(?|(candy)|(kiss)|(berry))` increments the ID by 1 instead of 4.

- `(?# )` Any text appearing in this group is ignored in the regex. Another option is enabling the x flag to allow `# comments` but it will also cause the regex engine to ignore space characters.  

- `(?> )` Atomic group match the longest possible substring in the group and don't allow later backtracking to reevaluate the group. It is not a capturing group. 
Example: The regular expression `a(bc|b)c` (capturing group) matches `abcc` and `abc`. The regex `a(?>bc|b)c` (atomic group) matches `abcc` but not `abc`.
When applied to `abc`, both regexes will match `a` to `a`, `bc` to `bc`, and then `c` will fail to match at the end of the string. Here their paths diverge. The regex with the capturing group has remembered a backtracking position for the alternation. The group will give up its match, `b` then matches `b` and `c` matches `c`. Match found! The regex with the atomic group, however, exited from an atomic group after `bc` was matched. At that point, all backtracking positions for tokens inside the group are discarded. In this example, the alternation’s option to try b at the second position in the string is discarded. As a result, when c fails, the regex engine has no alternatives left to try.


