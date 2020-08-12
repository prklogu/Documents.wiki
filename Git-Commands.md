 # **Basic Commands**

1. **Git Clone** - git clone `url`
2. **Git Commit** - git commit -m `commit message`
3. **Git Push** - git push -origin


***
 # **Steps to create new branch from remote branch**

**Step 1 - Add remote url to git console and fetch the branches**
1. git remote -v
2. git remote add upstream `git remote url`
3. git fetch upstream

**Step 2 - Create new branch from remote branch**

1. git checkout -b `new branch name` upstream/`remote branch name`

**Step 3 - Push the local branch to fork**

1. git push -u origin `new branch name`

***

