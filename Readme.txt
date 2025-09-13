(master)
mkdir PALCO_IT120_ACT1
cd PALCO_IT120_ACT1
git init
touch Profile.txt
touch Education.txt
touch Background.txt
touch Readme.txt
touch Test.py
git add .
git status
git add --all
git status
git commit -m "Add files"
git status
git branch Palco_B1
git branch Palco_B2
git branch Palco_B3
git branch Palco_B4
git branch
git checkout Palco_B1

(Branch 1)
git status
git add --all
git status
git commit -m "Add amends in Profile.txt update Readme.txt"
git status
git checkout Palco_B2

(Branch 2)
git checkout Palco_B1 -- Readme.txt
git status
git add --all
git commit -m "Add amends in Education.txt update Readme.txt"
git status
git checkout Palco_B3

(Branch 3)
git checkout Palco_B2 -- Readme.txt
git status
git rm Test.py
git status
git add --all
git status
git commit -m "Add amends in Background.txt remove Test.py"
git status
git checkout Palco_B4

(Branch 4)
git checkout Palco_B3 -- Readme.txt
git rm Test.py
git status
git add --all
git status
git commit -m "Update Readme.txt remove Test.py"
git status
git checkout master