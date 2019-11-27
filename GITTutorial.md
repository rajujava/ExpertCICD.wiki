What is Git?
	VERSION CONTROL TOOl
	Free
	OpenSource
	Distrubuted
	Linus

		WHO | WHAT | WHY | WHRER | WHEN
How to install git?
	WIndows - https://git-scm.com/ git-bash
	Linux 
		sudo apt-get install git
		sudo yum install git

SERVER-CLIENT VS DISTRIBUTED
-----------------------------------
cd /c
mkdir debold
cd bedold


Step 1 - create a repo
$ git init

Step 2 - Create a file
Using Editor

Step 3 - Mving a file from Wrking Dir to Staging Area
$ git add filename

# username - git config user.name "Raju"
# email - git config user.email "rajuk.bp@gmail.com"
# git config --list

Step 4 - Commit a file = Moving a changes from Staging to Repo
$ git commit -m"adding my first file"

Step 5 - History
$ git log

Step 6 - Where
$ git show commit-id


How to add all?
How come commit selective?
How to delete?
How to rename?
How to modify a file?

 git status

 git add .

 clear

 ls

 vi file1.txt

 git commit -m"commit" file4.txt

 git log

 git rm file1.txt

 git checkout 4d597c8

 git checkout master
 
Branching
	Local branch  - RW
	Temp - RW 
	Remote Branch - RO
	
