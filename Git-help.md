## Lecture notes

[Git Basics](https://workflowy.com/s/git-alapok/inBKmeAFUUMg3ntw)

## Git commands

### Repository management

`git init` creates repository

`git remote add origin <remote_repo_url>` links local repository to remote repository

`git push --set-upstream origin master` links local branch to remote branch (a commit is needed first)

`git clone <url>` clones existing remote repository to local machine

### Saving and syncing changes

`git add <file>` stages file

`git commit -m <message>` commits staged changes

`git --global user.name "John Smith"` and `git config --global user.email <email>` to set author information

`git push` uploads local commits to the remote repository

`git pull` downloads remote commits to local repository (creates a merge commit if local commits are present`

`git stash` saves uncommitted changes for later

`git stash pop` reloads changes most recently saved to stash

### Verifying changes to be committed

`git status` shows changed files in working tree, and their states: untracked/unstaged/staged

`git diff [filename]` shows file content changes since last commit (of all files if filename is not provided)

`git difftool` is the same as `git diff` but uses an external tool

### Interacting with the past

`git log` shows commit history, use `--pretty=oneline` for condensed format

`git blame <filename>` shows who edited each line of a file most recently

`git checkout <commit>` loads file contents at given commit to working directory (no uncommitted changes can be present)

`git checkout HEAD` returns to latest commit

`git revert <commit>` creates a commit that contains the inverse of the changes introduced by the given commit

`git reset <filename>` unstages file

`git reset --hard <filename>` discards changes made to a file since the last commit