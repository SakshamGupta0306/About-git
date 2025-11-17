This is only for writing the commands with their purpose

git --version: displays the version of the git installed
git status: shows the status of all the files

git config --global user.email "your-email@example.com": to configure ur email
git config --global user.name "Your Name": to configure ur name
git config --list: lists all your configurations(press q to exit)

git init: make it a git repositary(but before it preferably run git status to check whether it is being trackd or not otherwise initialising it again as a git repo may create a problem)

-(git init)-> working directory -(git add)-> staging area -(git commit)-> Repo -(git push)-> GitHub

git add .: staged all the files in the folder/directory
git add <file1> <file2>: staged <file1> and <file2>
// everytime when u make changes to the file u need to add it to the staging area 
git commit -m "commit message": commits the changes with a message about the change or anything
git log: it shows the all the commits of the repo
git log --oneline: just log in on line


.gitkeep: tells the git to keep tracking an empty folder as it is ignored by the git
.gitignore: tell the git to ignore all the file mentioned in it


# Branching

git branch:Tells u what all branches are there
git branch <branchName>:Makes the branch with that name
git switch <branchName>: switches to that branch name
git log - This command shows the commit history for the current branch.
git switch -c dark-mode - This command creates a new branch called dark-mode. the -c flag is used to create a new branch.
git checkout orange-mode - This command switches to the orange-mode branch.//Avoid using this instead prefer to use switch 
git branch -d <branch-name>:You can delete a branch
git branch -m <old-branch-name> <new-branch-name>:You can rename a branch

# Merging

git merge <branchName>: Merges the branch with the the branch u are currently in
// But dome time there could me some discrepesncies so you need to solve it manually
git merge --abort: to abort the merger 

# Comparing files or branches

git diff --staged: shows the changes between your last commit and the staging area
git diff <branch-name-one> <branch-name-two>   OR   git diff branch-name-one..branch-name-two: compares the difference between two branches.   
git diff <commit-hash-one> <commit-hash-two>: compares the difference between two commits.

# Git Stash:: 
Conflicting changes will not allow you to switch branches without committing the changes. Another alternative is to use the git stash command to save your changes in a temporary location.

git stash: saves your changes in a temporary location. It is like a stack of changes that you can access later.
git stash save "work in progress on X feature": same just to stash with some message
git stash list: You can view the list of stashes
git stash apply: You can apply the stash
git stash apply stash@{0}: You can apply the specific stash
git stash pop: apply and drop the stash
git stash drop: drop the stash
git stash apply stash@{0} <branch-name>: apply the stash to a specific branch
git stash clear: clear the stash

# Git Tags

git tag <tag-name>: create a tag
git tag -a <tag-name> -m "Release 1.0": create an annotated tag
git tag: list all tags
git tag <tag-name> <commit-hash>: tag a specific commit
git push origin <tag-name>: push tags to a remote repository
git tag -d <tag-name>: delete a tag 
git push origin :<tag-name>: delete a tag on a remote repository

# Git Rebase: 
use it rarely as it is very powerful tool
git rebase <branchet>: replay the commits from feature-branch on top of the latest changes in branchet.(Make sure to be in feature branch)

# Git Reflog: 
similar to git log but have the information of deleted branches and it is private so used when u  messed up rebase

git reflog: show you the history of your commits
git reflog <commit-hash>: find a specific commit
git reset --hard <commit-hash>: reset your branch to that reference//Prefer to use this one
git reset --hard HEAD@{1}: use HEAD@{n} to reset to the nth commit before the one you want to reset to.//But avoid using this

# GitHub
git remote -v:check the remote url setting
git remote add origin <url link>: To connect it to ur github repo
git push <remote-name> <branch-name>: to push on github.<remote-name> is generally origin and <branch-name> is main 
git push -u <remote-name> <branch-name>: same but just upstream meaning whenever u will push to the main branch it will push to the origin also so u need to run git push only
git push: after setting up the upstream u can directly push to main branch and origin remote