# Git Commands Cheat Sheet

## 1. Git Version Check
git --version

## 2. Initialize Git Repository
git init

## 3. Check Repository Status
git status

## 4. Add Files to Staging Area
# Add single file
git add filename

# Add all files
git add .

## 5. Commit Changes
git commit -m "Initial commit"

## 6. Check Commit History
git log

## 7. Create New Branch
git branch branch-name

## 8. Switch Branch
git checkout branch-name

# Create & switch branch together
git checkout -b branch-name

## 9. List All Branches
git branch

## 10. Delete Branch
git branch -d branch-name

## 11. Add Remote Repository (GitHub)
git remote add origin https://github.com/username/repo-name.git

## 12. Check Remote URL
git remote -v

## 13. Push Code to GitHub
git push origin main

# First time push
git push -u origin main

## 14. Pull Latest Code
git pull origin main

## 15. Clone Repository
git clone https://github.com/username/repo-name.git

## 16. Check Differences
git diff

## 17. Remove File from Staging
git reset filename

## 18. Undo Last Commit (Keep Changes)
git reset --soft HEAD~1

## 19. Undo Last Commit (Remove Changes)
git reset --hard HEAD~1

## 20. Remove Git Completely
rm -rf .git
📌 Tip (README ke liye)

---------------------------------------------------------------------------------------------------

## --- meri khudh ki likhi hui notes---
git revert hascode
<!-- change the revert -->
show detail ---
use git log --oneline 
<!-- how to merge and create a clone of code-->
# create clone 
--> git checkout -b branch-name
# switched to master branch 
--> git checkout master 
# merge the both code in one code 
--> git merge branch-name
# rebase
 rebase m hum log master m clone brances ko add kr dete h linear seqence m 
command - git rebase branch name
then hum error control krege 




