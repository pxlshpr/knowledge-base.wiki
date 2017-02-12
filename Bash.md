# Bash

| Sections |
| -------------------- |
| [Terminal](#terminal) | 
| [grep](#grep) |
| [regexp](#regexp) |
| [sed](#sed) |

Sections
--------
1. [Terminal](#terminal)
2. [grep](#grep)
3. [regexp](#regexp)
4. [sed](#sed)

## Terminal

- Type `Ctrl + V` followed by `Ctrl + J` to insert a newline in the terminal.


## grep

- Use `egrep` instead of `grep` to use the OR pipe `|` and specify more than one pattern to match.

Useful links 🔗
- [Grep - An introduction to grep and egrep. How to search for strings inside of files.](http://www.grymoire.com/Unix/Grep.html)


## regexp

- To modifier a character set to be 1 or more, instead of 0 or more, use  `[^<][^<]*` and not `[^<]+`

Useful links 🔗
- [Regular Expressions by Bruce Barnett](http://www.grymoire.com/Unix/Regular.html)


## sed

- Use `sed -E` in order to not have to escape `()` and other similar characters.
- Anchors are useful with sed when using regexp, as they are greedy and try to match as much as possible.

Useful links 🔗
- [Sed - An Introduction and Tutorial by Bruce Barnett](http://www.grymoire.com/Unix/Sed.html)