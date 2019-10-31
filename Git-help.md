# Lecture notes (HU)

[Git Basics](https://dynalist.io/d/AXVBfxsmNX5TcJLlKvoYpqsl)

[Advanced Git](https://dynalist.io/d/K5sHSIbVNsS26fMuDzjnFK6m)

# Git commands

## Repository management

`git init` creates repository

`git remote add origin <remote_repo_url>` links local repository to remote repository

`git push --set-upstream origin master` links local branch to remote branch (a commit is needed first)

`git clone <url>` clones existing remote repository to local machine

## Saving and syncing changes

`git add <file>` stages file

`git commit -m <message>` commits staged changes, use `--amend` to combine with last commit

`git --global user.name "John Smith"` and `git config --global user.email <email>` to set author information

`git push` uploads local commits to the remote repository (from active branch)

`git pull` downloads remote commits to local repository (and merges to active branch, use `--rebase` to rebase instead of merge)

`git fetch` only downloads remote branches without altering the local branches

## Verifying changes to be committed

`git status` shows changed files in working tree, and their states: untracked/unstaged/staged

`git diff [filename]` shows file content changes since last commit (of all files if filename is not provided)

`git difftool` is the same as `git diff` but uses an external tool

`git stash` saves uncommitted changes for later

`git stash pop` reloads changes most recently saved to stash

## Managing branches

`git branch` lists branches

`git branch <new-branch>` creates a new branch pointing to `HEAD` (currently loaded commit)

`git branch -d <branch>` deletes branch, use `-D` to force a delete even if it results in lost commits

`git checkout <branch>` switches active branch to given branch, and loads the referenced state to working directory

`git checkout -b <new-branch>` creates a new branch and switches active branch to it

`git merge <branch>` merges given branch to the active branch (only updates active branch)

`git rebase <branch>` copies commits from the active branch to the given branch

## Interacting with the past

`git log` shows commit history, use `--pretty=oneline` for condensed format

`git blame <filename>` shows who edited each line of a file most recently

`git checkout <commit>` loads file contents at given commit to working directory (no uncommitted changes can be present)

`git checkout <filename>` undoes uncommitted changes of a file

`git revert <commit>` creates a commit that contains the inverse of the changes introduced by the given commit

`git reset <filename>` unstages file

`git reset --hard <commit>` resets history to given commit

`git cherry-pick <commit1> <commit2> <...>` copies given commits to the active branch