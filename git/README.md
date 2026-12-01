# Git Cheat Sheet

## 1. Setup (once per machine)
```bash
git config --global user.name "Albert Vicente"   # Sets the name shown on your commits
git config --global user.email "you@email.com"   # Sets the email linked to your commits
git config --global init.defaultBranch main      # New repos start on "main" instead of "master"
git config --list                                # Shows your current Git configuration
```

## 2. Starting a repository
```bash
git init                      # Turns the current folder into a Git repository
git clone <url>               # Downloads a remote repository to your machine
git remote -v                 # Lists the remotes (e.g. GitHub) linked to this repo
git remote add origin <url>   # Links your local repo to a GitHub repo called "origin"
```

## 3. Everyday work
```bash
git status                    # Shows which files changed, are staged or untracked
git diff                      # Shows line-by-line changes not staged yet
git diff --staged             # Shows changes already staged for the next commit
git add <file>                # Stages one file for the next commit
git add .                     # Stages every change in the current folder
git commit -m "feat: message" # Saves the staged changes as a new commit
git log --oneline --graph --all  # Shows a compact history of all branches
```

## 4. Branches
```bash
git branch                    # Lists local branches (* marks the current one)
git branch -a                 # Lists local and remote branches
git switch -c feat/login      # Creates a new branch and moves to it
git switch main               # Moves to the main branch
git merge feat/login          # Merges feat/login into the branch you are on
git branch -d feat/login      # Deletes a branch only if it is already merged
git branch -D feat/login      # Force-deletes a branch, merged or not
```

## 5. Remote (GitHub)
```bash
git push -u origin feat/login    # First upload of a branch; links it to the remote
git push                         # Uploads new commits of the current branch
git pull                         # Downloads remote changes and merges them
git fetch                        # Downloads remote changes without merging
git fetch --prune                # Also removes references to branches deleted on GitHub
git push origin --delete feat/login  # Deletes the branch on GitHub
```

## 6. Undoing things
```bash
git restore <file>               # Discards unstaged changes in a file
git restore --staged <file>      # Unstages a file but keeps its changes
git commit --amend -m "new msg"  # Rewrites the last commit (only before pushing)
git reset --soft HEAD~1          # Undoes the last commit but keeps the changes staged
git revert <hash>                # Creates a new commit that undoes an old one (safe after push)
git stash                        # Temporarily saves uncommitted changes and cleans the folder
git stash pop                    # Brings back the last stashed changes
```

## 7. Commands I use
The combinations I run most, step by step.

**Start a new task**
```bash
git switch main               # Go to main
git pull                      # Get the latest version from GitHub
git switch -c feat/name       # Create a new branch for the task and move to it
```

**Save and upload my work**
```bash
git add .                     # Stage all my changes
git commit -m "feat: description"  # Save them as a commit
git push -u origin feat/name  # Upload the branch to GitHub to open a Pull Request
```

**Clean up after merging a Pull Request**
```bash
git switch main               # Leave the finished branch and go to main
git pull                      # Bring the merged changes into my local main
git branch -D feat/name       # Delete the finished branch locally
git push origin --delete feat/name  # Delete the finished branch on GitHub
git fetch --prune             # Remove leftover references to deleted remote branches
```

**Update my branch with the latest main**
```bash
git switch main               # Go to main
git pull                      # Get the latest changes
git switch feat/name          # Go back to my branch
git merge main                # Bring main's changes into my branch
```

**I started working on the wrong branch (nothing committed yet)**
```bash
git stash                     # Put my changes aside
git switch right-branch       # Move to the correct branch
git stash pop                 # Bring my changes back here
```

## 8. Commit messages (Conventional Commits)
Format: `type(optional scope): short description in imperative`

| Type | What it means | Example |
|---|---|---|
| feat | New feature | `feat: add GitHub login` |
| fix | Bug fix | `fix: handle missing .env file` |
| docs | Documentation only | `docs: update README` |
| style | Formatting, no logic change | `style: fix indentation in main.tf` |
| refactor | Restructure, same behavior | `refactor: split network module` |
| perf | Performance improvement | `perf: cache pricing query` |
| test | Add or fix tests | `test: add parser tests` |
| build | Build system or dependencies | `build: bump boto3 to 1.35` |
| ci | CI/CD pipelines | `ci: add terraform plan workflow` |
| chore | Maintenance, no app code | `chore: update .gitignore` |
| revert | Undo a previous commit | `revert: undo GitHub login feat` |

Add `!` after the type (`feat!:`) for a breaking change.


## 9. Branch names
Lowercase with hyphens and a type prefix: `feat/vpc-terraform`, `fix/s3-policy`, `docs/readme`.
