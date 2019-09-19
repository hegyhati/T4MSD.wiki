## Lecture notes

[Git Basics](https://workflowy.com/s/git-alapok/inBKmeAFUUMg3ntw)

## Git commands

`git init` creates repository

`git clone <url>` clones remote repository to local machine

`git add <file>` stages file

`git commit -m <message>` commits staged changes

`git push` uploads local commits to the remote repository

`git pull` downloads remote commits to local repository (creates a merge commit if local commits are present`

`git status` shows changed files in working tree, and their states: untracked/unstaged/staged

`git diff [filename]` shows file content changes since last commit (of all files if filename is not provided)

`git difftool` is the same as `git diff` but uses an external tool

`git log` shows commit history, use `--pretty=oneline` for condensed format