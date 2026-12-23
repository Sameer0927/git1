# Setup (first create an empty repo on GitHub/GitLab)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
mkdir prg5
cd prg5
git init
echo "Hello" > file1.txt
git add .
git commit -m "Initial commit"
git branch -M master
git remote add origin <repo-URL>
git push -u origin master

# STOP: on the website, add remote.txt to master and commit

# a) Fetch and rebase
git checkout master
echo "Local change" > local.txt
git add .
git commit -m "Local commit"
git fetch origin
git rebase origin/master
git log --oneline
git push origin master

# b) Merge with custom message
git checkout -b feature-branch
echo "New feature" > feature.txt
git add .
git commit -m "Add feature"
git checkout master
git merge --no-ff feature-branch -m "Merged feature-branch into master"
git log --oneline --graph

# Only if a rebase conflict occurs (edit the file first)
git add <file>
git rebase --continue
