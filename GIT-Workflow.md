# Branch and commit convention
## Branches
[Conventional Branches Helper](https://conventionalbranch.org/)

- `feature/` (or `feat/`): For new features (e.g., `feature/add-eda`, `feat/add-eda`)
- `bugfix/` (or `fix/`): For bug fixes (e.g., `bugfix/fix-smard-api`, `fix/api`)
- `chore/`: For non-code tasks like dependency, docs updates (e.g., `chore/update-dependencies`)


## Commits
[Conventional Commits Helper](https://www.conventionalcommits.org/en/v1.0.0/)
- `feat` Commits that `add`, `adjust `or `remove` a feature to/of/from the notebook
- `fix` Commits that `fix` a notebook bug of a preceded feat commit
- `refactor` Commits that rewrite or restructure code without altering API or UI behavior
- `perf` Commits are special type of refactor commits that specifically improve performance
- `style` Commits that address code style (e.g., white-space, formatting, missing semi-colons) and do not affect application behavior
- `test` Commits that add missing tests or correct existing ones
- `docs` Commits that exclusively affect documentation
- `build` Commits that affect build-related components such as build tools, dependencies, project version, ...
- `chore` Commits that represent tasks like initial commit, modifying .gitignore, ...


***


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

***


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

***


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


***


# Notebook Merge Conflicts

When a merge conflict occurs

Run the following command to open the merge tool:
```shell
nbdime mergetool
```