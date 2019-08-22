# Git

Sections
--------
1. [Workflows](#1-workflows)
2. [Branching](#2-branching)
3. [Making Changes](#3-making-changes)
4. [Tagging](#4-tagging)
5. [Exporting](#5-exporting)

## 1. Workflows

| Command | Comments |
| ---     | ---      |
| `git pull` |  *pull = fetch + merge*<br>Always pull after committing. |
| `git remote show origin` | Lists out all remote branches (along with some other details). | 
| `git ls-remote`| List all references (branches and heads) along with the SHA1 of their latest commits. |
| `git fetch` | `git fetch` just "downloads" the changes from the remote to your local repository. |
| `git pull` | `git pull` downloads the changes and merges them into your current branch. |

## 2. Branching
| Command | Comments |
| ---     | ---      |
| <pre lang="git">git checkout -b `<branch>`<br>git push -u origin `<branch>` | Create a branch and switch to it at the same time. |
| <pre lang="git">git checkout master<br>git pull<br>git pull origin `<branch>`<br>git push | Merge a branch into master. |
| `git push -d origin <branch>` | Delete a remote branch |
| `git branch -d <branch>` | Delete a local branch |

## 3. Making Changes

| Command | Comments |
| ---     | ---      |
| <pre lang="git">git rm -r --cached `<folder>`<br>git commit -a -m "Removes `<folder>`"</pre> | Forget a folder (or file) that had been committed earlier. |
| `git reset --hard <commit_hash>` | Revert repo to a previous commit |

## 4. Tagging

| Command | Comments |
| ---     | ---      |
| <pre lang="git">git tag 0.1<br>git push --tags"</pre> | Tag the last commit and push the tag(s). |
| <pre lang="git">git tag -d 0.1<br>git push origin :0.1"</pre> | Delete a tag and push the change. |
| `git tag` | List local tags. |
| `git ls-remote --tags origin` | List remote tags on origin. |

## 5. Exporting

| Command | Comments |
| ---     | ---      |
| `git archive --format zip --output /full/path/to/zipfile.zip <commit_hash>` | Export a zip archive of a specific commit. |