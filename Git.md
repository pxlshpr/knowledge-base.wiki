# Git

Sections
--------
1. [Basics](#1-basics)
2. [Branching](#2-branching)
3. [Making Changes](#3-making-changes)
4. [Tagging](#4-tagging)
5. [Exporting](#5-exporting)

## 1. Basics

| Command | Comments |
| ---     | ---      |
| <pre lang="git">git fetch | `git fetch` just "downloads" the changes from the remote to your local repository. |
| <pre lang="git">git pull | `git pull` downloads the changes and merges them into your current branch, making it a `fetch` + `merge`.<br>*Always pull after committing.*|
| <pre lang="git">git ls-remote| List all references (branches and heads) along with the SHA1 of their latest commits. |

## 2. Branching
| Command | Comments |
| ---     | ---      |
| <pre lang="git">git branch | List branches (the asterisk denotes the current branch) |
| <pre lang="git">git branch -a | List all branches (local and remote) |
| <pre lang="git">git checkout -b `<branch>`<br>git push -u origin `<branch>` | Create a branch and switch to it at the same time. |
| <pre lang="git">git checkout master<br>git pull<br>git pull origin `<branch>`<br>git push | Merge a branch into master. |
| <pre lang="git">git push -d origin `<branch>` | Delete a remote branch |
| <pre lang="git">git branch -d `<branch>` | Delete a local branch |

## 3. Making Changes

| Command | Comments |
| ---     | ---      |
| <pre lang="git">git rm -r --cached `<folder>`<br>git commit -a -m "Removes `<folder>`"</pre> | Forget a folder (or file) that had been committed earlier. |
| <pre lang="git">git reset --hard `<commit_hash>` | Revert repo to a previous commit |

## 4. Tagging

| Command | Comments |
| ---     | ---      |
| <pre lang="git">git tag 0.1<br>git push --tags"</pre> | Tag the last commit and push the tag(s). |
| <pre lang="git">git tag -d 0.1<br>git push origin :0.1"</pre> | Delete a tag and push the change. |
| <pre lang="git">git tag | List local tags. |
| <pre lang="git">git ls-remote --tags origin | List remote tags on origin. |

## 5. Exporting

| Command | Comments |
| ---     | ---      |
| <pre lang="git">git archive --format zip --output /full/path/to/zipfile.zip `<commit_hash>` | Export a zip archive of a specific commit. |