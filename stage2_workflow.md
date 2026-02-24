# Stage 2: Version Control Workflow (Application)

Scenario:
Code has been added to train.py and utils.py.
We want to stage only these files, commit them, and push to GitHub.

Step 1: Stage specific files
git add train.py utils.py
This stages only the modified files.

Step 2: Commit the changes
git commit -m "Add training script and utilities"
This saves the changes in Git history.

Step 3: Ensure branch is main
git branch -M main
This ensures the branch name is main.

Step 4: Create repository on GitHub
Create a new repository named ml-project on GitHub using the website.

Step 5: Link local repository to GitHub
git remote add origin https://github.com/yourusername/ml-project.git
This connects local repository to GitHub.

Step 6: Push to GitHub
git push -u origin main
This pushes commits to GitHub and sets upstream tracking.

Final Command Sequence:
git add train.py utils.py
git commit -m "Add training script and utilities"
git branch -M main
git remote add origin https://github.com/yourusername/ml-project.git
git push -u origin main

This completes Stage 2.