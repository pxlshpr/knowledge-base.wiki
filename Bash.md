# Bash

Sections
--------
1. [Terminal](#1-terminal)
2. [grep](#2-grep)
3. [regexp](#3-regexp)
4. [sed](#4-sed)

## 1. Terminal

#### Pro Tips:
- Type `Ctrl + V` followed by `Ctrl + J` to insert a newline in the terminal


## 2. grep

#### Pro Tips:
- Use `egrep` instead of `grep` to use the OR (`|`) pipe and specify more than one pattern to match.

#### Reading:
- [Grep - An introduction to grep and egrep. How to search for strings inside of files.](http://www.grymoire.com/Unix/Grep.html)


## 3. regexp

#### Pro Tips:
- To have a character modifier set to be 1 or more, instead of 0 or more, use  `[^<][^<]*` and not `[^<]+`

#### Reading:
- [Regular Expressions by Bruce Barnett](http://www.grymoire.com/Unix/Regular.html)


## 4. sed

#### Pro Tips:
- Use `sed -E` in order to not have to escape `()` and other similar characters.
- Anchors are useful with sed when using regexp, as they are greedy and try to match as much as possible.

#### Reading:
- [Sed - An Introduction and Tutorial by Bruce Barnett](http://www.grymoire.com/Unix/Sed.html)

## 5. File manipulation

Run this to remove trailing whitespace from all swift files (to pass the linter).  
```
find . -name '*.swift' | xargs -I{} sed -i '' 's/[[:space:]]*$//g' {}
```
*[source](http://villageblacksmith.consulting/removing-whitespace-mac)*
