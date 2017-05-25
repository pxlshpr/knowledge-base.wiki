# Dev Tools

Sections
--------
1. [Git](#1-git)
2. [CI](#2-continuous-integration)

## 1. Git

| Command | Comments |
| ---     | ---      |
| <pre lang="git">git pull</pre> |  *pull = fetch + merge*<br>Always pull after committing. |
|  <pre lang="git">git rm -r --cached `<folder>`<br>git commit -a -m "Removes `<folder>`"</pre> | Forget a folder (or file) that had been committed earlier. |
| <pre lang="git">git remote show origin</pre> | Lists out all remote branches (along with some other details). | 
| <pre lang="git">git ls-remote</pre> | List all references (branches and heads) along with the SHA1 of their latest commits. |
| <pre lang="git">git fetch</pre> | Updates your remote references. |
| <pre lang="git">git remote -r</pre> | List out all remote branches (only works after a `fetch`). |

## 2. Continuous Integration

#### Reading:
- [Travis CI vs Jenkins](http://stackoverflow.com/questions/32422264/jenkins-vs-travis-ci-which-one-would-you-use-for-a-open-source-project)