# Git

Sections
--------
1. [Standard Procedures](#1-standard-procedures)
2. [Making Changes](#2-making-changes)

## 1. Workflows

| Command | Comments |
| ---     | ---      |
| `git pull` |  *pull = fetch + merge*<br>Always pull after committing. |
| `git remote show origin` | Lists out all remote branches (along with some other details). | 
| `git ls-remote`| List all references (branches and heads) along with the SHA1 of their latest commits. |
| `git fetch` | Updates your remote references. |
| `git remote -r` | List out all remote branches (only works after a `fetch`). |
| <pre lang="git">git checkout -b `<branch_name>`<br>git push -u origin `<branch_name>` | Create a branch and switch to it at the same time. |
| <pre lang="git">git checkout master<br>git pull<br>git pull origin `<branch_name>`<br>git push | Merge a branch into master. |

## 2. Making Changes

| Command | Comments |
| ---     | ---      |
| <pre lang="git">git rm -r --cached `<folder>`<br>git commit -a -m "Removes `<folder>`"</pre> | Forget a folder (or file) that had been committed earlier. |
| `git reset --hard <commit_hash>` | Revert repo to a previous commit |
| `git push --delete origin <branch_name>` | Delete a remote branch |
| `git branch -d <branch_name>` | Delete a local branch |

## 3. Exporting

| Command | Comments |
| ---     | ---      |
| `git archive --format zip --output /full/path/to/zipfile.zip <commit_hash>` | Export a zip archive of a specific commit. |

## 4. Tagging

| Command | Comments |
| ---     | ---      |
| <pre lang="git">git tag 0.1<br>git push --tags"</pre> | Tag the last commit and push the tag(s). |
| <pre lang="git">git tag -d 0.1<br>git push origin :0.1"</pre> | Delete a tag and push the change. |
| `git tag` | List local tags. |
| `git ls-remote --tags origin` | List remote tags on origin. |