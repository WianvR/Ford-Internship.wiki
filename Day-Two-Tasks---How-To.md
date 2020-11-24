### Create & Push New Branch
See available branches

    git branch
Make new branch

    git branch NAME
Move to branch

    git checkout NAME
Push new branch to repository + create association branch to repo so only git push/ pull needed in future.

    git push -u repo new-branch
See all branches

    git branch -a
### Merge Branch
Switch to master
    
    git checkout master
Check for updates on master

    git pull repo master
Display branches merged so far

    git branch --merged

Merge the new branch

    git merge new-branch
Push changes to remote repo

    git push repo master
### Deleting Branch
Check available branches

    git branch --merged
Delete branch locally

    git branch -d branch-name
Check local branch deletion + remote existence

    git branch -a
Delete remote branch

    git push repo --delete branch-name



