## Clone repo
`git clone -b <branch> <the url from the repo>`

## Create branch
`git checkout -b <new branch> <source branch>`

## Switch to new branch and bring over uncommitted changes
`git switch -c <new branch>`

## Switch to an existing branch
`git checkout main`

## Get latest from remote branch
`git pull origin main`

## Commit and push
`git status`  
`git add <filename>`  
`git commit -m "comments of what you changed"`  
`git push origin <branch>`  

## Add local to remote repo
`git status`  
`git init`  
`git remote add origin https://github.com/gcxchange-gcechange/spfx-poc-stats`  
`git add --all`  
`git commit -m "initial commit"`  
`git push origin main`  

## Undo all local changes
`git reset --hard HEAD^`

## Delete branch
`git branch -d <branch>`

Git will not let you delete the branch you are currently on so you must make sure to checkout a branch that you are NOT deleting. For example: `git checkout main`

