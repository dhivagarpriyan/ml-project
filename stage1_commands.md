# Stage 1: Basic Setup (Foundation)

Objective:
Set up a new Python ML project with Git version control using Unix/Linux commands.

Step 1: Create a new directory
mkdir ml-project
This creates a new folder called ml-project.

Step 2: Navigate into the directory
cd ml-project
This moves into the project folder.

Step 3: Initialize a Git repository
git init
This initializes an empty Git repository.

Step 4: Create required project files
type nul > train.py && type nul > predict.py && type nul > utils.py && type nul > README.md
This creates four empty files:
- train.py
- predict.py
- utils.py
- README.md

Step 5: Check repository status
git status
This shows the current state of the repository.

Final Command Sequence:
mkdir ml-project
cd ml-project
git init
touch train.py predict.py utils.py README.md
git status

This completes Stage 1.