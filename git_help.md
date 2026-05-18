# Git Basics Cheat Sheet

## Configure Git
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --list

## Clone Repository
git clone https://github.com/user/project.git
cd project

## Initialize Repository
git init

## Check Status
git status

## See Changes
git diff
git diff --cached

## Add Files
git add file.txt
git add .

## Commit Changes
git commit -m "Fixed login bug"

## View Commit History
git log
git log --oneline
git log --oneline --graph --all

## Connect to GitHub
git remote add origin https://github.com/user/project.git
git remote -v

## Push to GitHub
git push -u origin main
git push

## Pull Latest Changes
git pull

## Fetch Only
git fetch

## Branches
git branch feature-login
git checkout feature-login
git switch feature-login
git checkout -b feature-login
git branch
git branch -a

## Merge Branches
git checkout main
git merge feature-login

## Delete Branch
git branch -d feature-login
git branch -D feature-login

## Undo Changes
git restore file.txt
git checkout -- file.txt
git restore --staged file.txt

## Reset Commits
git reset --soft HEAD~1
git reset --hard HEAD~1

## Blame
git blame file.txt

## .gitignore Example
node_modules/
.env
dist/
build/
.gradle/

## Authentication
gh auth login

## SSH Setup
ssh-keygen -t ed25519 -C "you@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub

## Clone Using SSH
git clone git@github.com:user/project.git

## Typical Daily Workflow
git pull
git status
git diff
git add .
git commit -m "Describe changes"
git push

## Useful Commands
git stash
git stash pop
git log -- file.txt
git ls-remote

## Practice Repository
mkdir git-test
cd git-test
git init