# Git

Sections
--------
1. [FAQ](#1-faq)

## 1. FAQ

1. `git pull` *before* or *after* `git commit`?

   > pull = fetch + merge.
   > 
   > You need to commit what you have done before merging.
   > 
   > So pull after commit.
 
   *from [StackOverflow](http://stackoverflow.com/questions/18529206/when-do-i-need-to-do-git-pull-before-or-after-git-add-git-commit)*

2. How to make git **forget about a file** that's been added to `.gitignore`?

   > `git rm --cached <file>`

   *from [StackOverflow](http://stackoverflow.com/questions/1274057/how-to-make-git-forget-about-a-file-that-was-tracked-but-is-now-in-gitignore)*