# Stage 3: Collaborative Workflow (Synthesis)

Scenario:
Remote repository has updated predict.py and README.md.
Local repository has modified utils.py and a new file config.py (uncommitted).

Important Rule:
Always commit local changes before pulling remote updates.

Step 1: Check repository status
git status
This shows modified and untracked files.

Step 2: Stage local changes
git add utils.py config.py
This stages local modifications.

Step 3: Commit local changes
git commit -m "Update utils.py and add config.py"
This saves local work before merging.

Step 4: Retrieve teammate’s changes
git pull origin main
This fetches and merges updates from GitHub.

Step 5: Push final combined work
git push origin main
This uploads local commits to GitHub.

Potential Issues:

1. Uncommitted changes block pull
Solution:
git add .
git commit -m "Save local changes"

OR
git stash
git pull origin main
git stash pop

2. Push rejected
Solution:
git pull origin main
git push origin main

3. Merge conflicts
Open file, resolve conflicts, then:
git add filename
git commit -m "Resolve merge conflict"
git push origin main

Best Practices:
- Pull before starting work
- Commit small changes frequently
- Write meaningful commit messages
- Avoid force push on shared branches
- Use feature branches for large changes

Final Workflow Summary:
git status
git add utils.py config.py
git commit -m "Update utils.py and add config.py"
git pull origin main
git push origin main

This completes Stage 3.