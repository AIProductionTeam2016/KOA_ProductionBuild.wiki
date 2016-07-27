#Git Instructions
For this project, we will be using git for source / version control.
***

# NEVER ACCESS, WORK ON, or PUSH TO DEVELOP / MASTER

### FOR A NEW BRANCH:
SPEAK WITH MOSES
***

### To access your branch (* = your branch name):
git checkout _feature-*_

### At the start of each work day, pull the current version of develop to your branch
git checkout _feature-*_

git pull origin develop     (Update your local branch with current develop build)

git push origin _feature-*_ (Update your remote branch with current develop build)

### To add your changes; MAKES SURE YOU ARE ON YOUR BRANCH
git add _filename_

### To commit (document) your changes for the recently added files
git commit -m "Write a description of the changes that you just added."

### To push your changes to git; You must have checked out your branch 1st
# YOU MUST NOT BE ON DEVELOP / MASTER

git push origin _feature-*_
