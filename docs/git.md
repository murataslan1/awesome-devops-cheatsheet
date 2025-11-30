# 📝 Git & Version Control

[← Back to Main](../README.md)

## Quick Reference

| Command | Purpose |
|---------|---------|
| `git clone <url>` | Clone repository |
| `git pull --rebase` | Pull with rebase |
| `git add -p` | Interactive staging |
| `git commit --amend` | Edit last commit |
| `git stash` | Stash changes |
| `git rebase -i HEAD~n` | Interactive rebase |
| `git cherry-pick <sha>` | Apply specific commit |

---

## Branching Strategies

### Trunk-Based Development (Recommended)

```
main ─────●─────●─────●─────●─────●─────
           \   /       \   /
            ● ●         ● ●
          (short-lived feature branches)
```

- Merge to `main` frequently (daily)
- Use feature flags for unfinished work
- Best for continuous deployment

### GitFlow

```
main    ─────────────●─────────────●────
                    /             /
hotfix            ●             ●
                 /             /
release   ──────●─────────────●────
               /             /
develop ●────●────●────●────●────●────
         \  /      \  /
          ●●        ●●
        (feature) (feature)
```

- Long-lived branches
- Good for versioned releases
- More complex merging

---

## Daily Workflow

### Starting Work

```bash
# Update main
git checkout main
git pull --rebase origin main

# Create feature branch
git checkout -b feature/my-feature

# Or from specific branch
git checkout -b hotfix/fix-bug origin/release/1.0
```

### Committing

```bash
# Stage all changes
git add .

# Stage specific files
git add file1.js file2.js

# Interactive staging (partial file changes)
git add -p

# Commit with message
git commit -m "feat: add user authentication"

# Commit with body
git commit -m "feat: add user auth" -m "Implements JWT-based authentication"
```

### Conventional Commits

```
feat: add user authentication
fix: resolve login timeout issue
docs: update API documentation
style: format code with prettier
refactor: extract auth service
test: add unit tests for login
chore: update dependencies
```

### Syncing

```bash
# Fetch all remotes
git fetch --all

# Pull with rebase (cleaner history)
git pull --rebase origin main

# Push feature branch
git push -u origin feature/my-feature

# Force push (after rebase - use carefully!)
git push --force-with-lease
```

---

## Advanced Operations

### Stash

```bash
# Stash changes
git stash
git stash save "WIP: feature description"

# List stashes
git stash list

# Apply latest stash
git stash pop

# Apply specific stash
git stash apply stash@{2}

# Drop stash
git stash drop stash@{0}

# Clear all stashes
git stash clear
```

### Interactive Rebase

```bash
# Rebase last 3 commits
git rebase -i HEAD~3

# Commands in editor:
# pick   - keep commit
# squash - combine with previous
# reword - change message
# edit   - stop for amending
# drop   - remove commit
```

### Cherry-Pick

```bash
# Apply specific commit
git cherry-pick abc123

# Cherry-pick without commit
git cherry-pick -n abc123

# Cherry-pick range
git cherry-pick abc123^..def456
```

### Reset

```bash
# Soft reset (keep changes staged)
git reset --soft HEAD~1

# Mixed reset (keep changes unstaged)
git reset --mixed HEAD~1

# Hard reset (discard changes)
git reset --hard HEAD~1

# Reset to remote
git reset --hard origin/main
```

### Revert (Safe for shared branches)

```bash
# Revert a commit
git revert abc123

# Revert without commit
git revert -n abc123
```

---

## Debugging

### Bisect (Find bug-introducing commit)

```bash
# Start bisect
git bisect start

# Mark current as bad
git bisect bad

# Mark known good commit
git bisect good abc123

# Git will checkout commits for you to test
# After testing:
git bisect good  # or
git bisect bad

# End bisect
git bisect reset
```

### Log & History

```bash
# Pretty log
git log --oneline -10

# Graph view
git log --graph --oneline --all

# By author
git log --author="name"

# By date
git log --since="1 week ago"
git log --after="2024-01-01"

# Search commit message
git log --grep="fix"

# Search code changes
git log -S "function_name"
```

### Diff

```bash
# Unstaged changes
git diff

# Staged changes
git diff --staged

# Between branches
git diff main..feature/branch

# Specific file
git diff HEAD~3 -- file.js

# Show changed files only
git diff --name-only main..feature
```

### Blame

```bash
# Show who changed each line
git blame file.js

# Show specific lines
git blame -L 10,20 file.js
```

---

## Git Config

```bash
# User config
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

# Default branch
git config --global init.defaultBranch main

# Useful aliases
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.last "log -1 HEAD"

# Auto-prune on fetch
git config --global fetch.prune true

# Rebase by default on pull
git config --global pull.rebase true
```

---

## Clean Up

```bash
# Remove untracked files (dry run)
git clean -n

# Remove untracked files
git clean -fd

# Remove ignored files too
git clean -fdx

# Prune remote branches
git remote prune origin
git fetch --prune
```

---

[← Back to Main](../README.md) | [Previous: Linux](linux.md) | [Next: CI/CD →](cicd.md)
