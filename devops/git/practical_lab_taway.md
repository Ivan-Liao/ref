# Exercise 1 Commits and Pulls
## shows commits that exist in origin/main that are not in main
`git log --oneline main..origin/main`

## shows file level changes that exist in origin/main that are not in main
`git diff --name-status origin/master..master`

# Exercise 2 Commits and Pulls with branches
## shows commits on current branch, with graph, with all commits
`git log --oneline --graph --all`

## merge into main and push
```
git switch main
git merge feature/greeting
git push
```

## delete branch
git branch -d feature/greeting

## pull results
git pull
git log --oneline --graph

# Exercise 3
## shortcut to skip git add .
git commit -am

## Bail out with `git merge --abort`. 

## Also try `git checkout --ours <file path>` and `--theirs <file path>` on a conflicted file. Undo with git checkout -m on the file.

# Exercise 4 using rebase
git checkout <branch>
git rebase origin/main
Rebase locally, squash merge onto main branch

# Exercise 5 revert, amend, reset, restore
```sh
git commit --amend -m "Update notes and add extra"

git reset --soft HEAD~1    # changes stay staged
git reset HEAD~1           # (mixed) changes stay in working dir, unstaged
git reset --hard HEAD~1    # Throw away a local commit and changes entirely
git reset --hard           # Throw away local changes entirely

git restore --source=HEAD~1 --staged <file> # soft reset equivalent on specific file
git restore --source=<commit-hash> <file> # hard reset equivalent on specific file

git log --oneline            # find the bad commit hash
git revert <hash>
git push
git pull
git log --oneline
```

# Exercise 6 Stash work
git stash list             # lists all stashes
git stash                  # creates stash with generic message (careful can look like a duplicate if same commit and same hash)
git stash push -m '<message>' # create stash with custom message
git stash pop stash@{<x>}  # pops stash with index x
git stash pop              # pops stash with index 0
git stash apply            # safer alternative to pop, keeps stash in stash list
git stash drop

# Exercise 7 cherry pick

# Low Priority
1. Line level changes unstaged / before git add
   1. `git diff`
2. Line level changes after staging / after git add
   1. `git diff --staged`
3. Show most recent commit
   1. `git show HEAD`
