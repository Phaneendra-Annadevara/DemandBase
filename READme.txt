Created empty readme

1.git init
2.git status (displays existing folders directories..)
3.git add <file-name>
4.git commit -m "message" (insertions...,first commit)
5.git log
6.git restore <file-name>: (discard current unstaged changes)
7.git reset --hard <commitHash> : (deletes the commits till the mentioned head from current head)
    pasting the yellow series in git log
8. git push (push all tha changes or files )
9.ssh key genreation
10.git push
11.git pull


Commands to push code into git hub from vscode
1. remove existing git 
   rm -rf .git
2. git init
3. cd if needed
4. git add .
5. git commit -m "Message"
6. git branch -M main //rename branch to main 
7. git remote add origin (githublink)
8. git push -u origin main



# 1. Create the folder and move into it
mkdir my-project
cd my-project

# 2. Initialize a local Git repository
git init

# 3. Create a sample file (optional) and stage all files
echo "# My Project" > README.md
git add .

# 4. Save the first snapshot (commit)
git commit -m "Initial commit"

# 5. Rename the default branch to main (if needed) and link GitHub
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git

# 6. Upload your local commits to GitHub
git push -u origin main