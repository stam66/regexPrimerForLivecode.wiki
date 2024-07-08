## Metacharacters

`\` is always a meta-character.  The meta-characters listed below need to be escaped with a `\` if used to match text.
Other chars are meta-characters just _sometimes_, otherwise are considered string literals.

The following tables lists all of them, summarises their use, and where to use. In some cases, their meaning varies depending on various pattern modifiers that alter the default behaviours - see the Flags / Modifiers section.


| Char | Meaning                                   | Comment                                |
| ---- | ----------------------------------------- | -------------------------------------- |
| \\   | Escape the next character                 | Always, except when escaped by another |
| ^    | Match beginning of string or line         | Outside a  [ ]                         |
| ^    | Negaties character set                    | Inside a [ ]                           |
| [ ]  | character list / class                   |                                        |
| .    | Match any char except newline             | Unless `(?s)` flag is set                |
| $    | End of string or line                     | Depending on if `(?m)` flat is set       |
| \|    | Or                                        |                                        |
| ( )  | Group values or capture group             | Not inside a [ ]                       |
| \*   | Matches preceding element 0 or more times |                                        |
| +    | Matches preceding element 1 or more times |                                        |
| ?    | Matches preceding element 0 or 1 times    |                                        |
| { }  | Replication                               |                                        |
| -    | Indicates a range                         |                                        |
| #  | comment                                   | Only if `(?x)` flag is set               |



See [full cheatsheet](regex-cheatsheet)