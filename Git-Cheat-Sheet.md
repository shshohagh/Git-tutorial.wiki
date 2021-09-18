# Git CLI

git init

git add --all

git add -A

git add *

git add *.txt

git add .

git reset

git log

git status

git commit -m "This is our first commit"

header.php : echo "This is header";

git log

git status

git add header.php

git commit -m "We have change the header"

git reset HEAD`

git remote add origin https://github.com/sksitfirm/Git-Tutorial.git

git push -u origin master

git clone https://github.com/sksitfirm/Git-Tutorial.git

git pull https://github.com/sksitfirm/Git-Tutorial.git

# GIT REMOVE - RM

git reset

git reset --hard

git rm two.txt

git rm two.txt -f

git rm --cached two.txt

git rm -r folder

# BRANCHING WITH GIT

git branch

git branch branch1

git checkout branch1

git checkout -b branch12

git diff branch1..branch2

git merge branch1

git branch -d branch1

git merge main -m "marging on branch1with mian"

git merge branch1-m "marging on main with branch1

# GIT PUSH< FETCH & PULL

git push origin main

git fetch , git merge OR git pull



# …or create a new repository on the command line

echo "# Git-Tutorial" >> README.md

git init

git add README.md

git commit -m "first commit"

git branch -M main

git remote add origin https://github.com/sksitfirm/Git-Tutorial.git

git push -u origin main


# …or push an existing repository from the command line

git remote add origin https://github.com/sksitfirm/Git-Tutorial.git

git branch -M main

git push -u origin main