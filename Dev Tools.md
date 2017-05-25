# Dev Tools

Sections
--------
1. [Git](#1-git)
2. [CI](#2-continuous-integration)

## 1. Git

| Command | Comments |
| ---     | ---      |
| `git pull` |  *pull = fetch + merge*<br>Always pull after committing. |
|  <pre lang="git">git rm -r --cached `<folder>`<br>git commit -a -m "Removes `<folder>`"</pre> | Forget a folder (or file) that had been committed earlier. |
| `git remote show origin` | Lists out all remote branches (along with some other details). | 
| `git ls-remote`| List all references (branches and heads) along with the SHA1 of their latest commits. |
| `git fetch` | Updates your remote references. |
| `git remote -r` | List out all remote branches (only works after a `fetch`). |
| <pre lang="git">git checkout master<br>git merge `<branch_name>`<br>git push origin --delete `<branch_name>`<br>git branch -d `<branch_name>` | Merging a branch into master and deleteing it both remotely and locally. |
## 2. Continuous Integration

#### Reading:
- [Travis CI vs Jenkins](http://stackoverflow.com/questions/32422264/jenkins-vs-travis-ci-which-one-would-you-use-for-a-open-source-project)