# Starting a new feature branch

```shell
# Make sure you are on main and up to date
git switch main
git pull

# Create and switch to a new feature branch
git switch -c feature/your-feature-name

# Do your work...
# ... e.g. edit notebook.ipynb ...

# Stage and commit
git add notebook.ipynb
git commit -m "feat: describe what you did"

# Push and set upstream tracking (first time after creating the branch)
git push -u origin feature/your-feature-name

# → Open a Pull Request on GitHub
```

# Update your branch with the latest main
## Option A: Merge (Safe - preserves history)

```shell
# Switch to your feature branch
git switch feature/your-feature-name

git fetch origin
git merge origin/main

# Resolve conflicts if any, then:

git add <resolved-files>
git commit
git push
```

## Option B: Rebase (clean linear history)

```shell
# Switch to your feature branch
git switch feature/your-feature-name

git fetch origin
git rebase origin/main

# Resolve conflicts per commit
# git add + git rebase --continue

git push --force-with-lease  # required after rebase
```

# Pull Requests
```shell
# Create your feature
# → Open a Pull Request on GitHub
# Merge or Squash Merge

# Verify changes
git switch main
git pull

# Delete remote branch (in pull request click "delete branch")

# Delete local branch
git branch -d feature/your-branch-name

# Clean up stale remote-tracking references (optional but tidy)
git fetch --prune
```