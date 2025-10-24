# Git Workflow Guide

## Branch Structure
- `main` - Production (protected, no direct pushes)
- `NWL` - Development branch (all PRs go here first)
- `gagan`, `sachin`, `raghav` - Personal feature branches

---

## Initial Setup (One Time Only)
```bash
# Clone the repository
git clone <repo-url>
cd <repo-name>

# Fetch all branches
git fetch

# View all branches
git branch -a

# Create your personal branch from main
git checkout main
git checkout -b <your-branch-name>  # e.g., gagan, sachin, raghav
git push -u origin <your-branch-name>
```
## If Branches Already Exist Remotely
```bash
git checkout -b gagan origin/gagan
git checkout -b sachin origin/sachin
git checkout -b raghav origin/raghav
```

---

## Daily Commands

### Start of Day
```bash
git checkout <your-branch>

# Get latest changes from remote
git fetch

# Pull your own updates
git pull

# Pull latest nwl changes into your branch (since everyone merges to nwl)
git pull origin nwl
```
---

## Creating a Pull Request

### Before Creating PR
```bash
# Check status frequently
git status

# Get latest nwl changes (IMPORTANT: since everyone merges here)
git pull origin nwl

# Add and commit changes
git add .
git commit -m "feat: descriptive message about what you did"

# Push your updated branch
git push

```

### After Your PR is Merged
```bash
# Update nwl locally
git checkout nwl
git pull

# Update your branch with merged changes
git checkout <your-branch>
git pull origin nwl  # Get everyone's merged changes from nwl
```
### After merging to main

```bash

#For the nwl branch:
git checkout nwl
git pull origin main
git push origin nwl

#For the branch:
git checkout gagan
git pull origin main
git push origin gagan
```
---

## Troubleshooting

Merge Conflicts

* Git will mark conflicted files
* Open the files and look for <<<<<<<, =======, >>>>>>>
* Edit to keep the correct code
* Remove the conflict markers
* Save the file
* Run:

```bash
git add <file-name>
git commit -m "resolved merge conflicts"
git push
```
### Branch Out of Sync

```bash
# Get latest from nwl (where everyone's work is)
git pull origin nwl

# If too many conflicts, stash and reapply
git stash
git pull origin nwl
git stash pop

```
---

## 📋 Quick Reference Card

### Daily Commands
| When | Commands |
|------|----------|
| **Start work** | `git checkout <branch>` → `git fetch` → `git pull` → `git pull origin nwl` |
| **Save work** | `git add .` → `git commit -m "message"` → `git push` |
| **Before PR** | `git pull origin nwl` → `git push` → Create PR |
| **After PR merged** | `git pull origin nwl` |
| **Check status** | `git status` → `git log --oneline -5` |

### Commit Convention
| Prefix | Purpose | Example |
|--------|---------|---------|
| `feat:` | New feature | `feat: add user authentication` |
| `fix:` | Bug fix | `fix: resolve login timeout` |
| `docs:` | Documentation | `docs: update API guide` |
| `style:` | Formatting | `style: fix indentation` |
| `refactor:` | Code restructuring | `refactor: simplify auth logic` |
| `test:` | Adding tests | `test: add login tests` |
| `chore:` | Maintenance | `chore: update dependencies` |

### Useful Commands
| Action | Command | Description |
|--------|---------|-------------|
| **View tree** | `git log --graph --oneline -20` | See branch structure |
| **Check changes** | `git diff origin/nwl` | Compare with nwl |
| **See commits to push** | `git log origin/HEAD..HEAD --oneline` | What will be pushed |
| **Undo last commit** | `git reset --soft HEAD~1` | Keep changes |
| **Discard changes** | `git reset --hard origin/<branch>` | ⚠️ Loses work |
| **Stash work** | `git stash` → `git stash pop` | Temporary save |
| **Branch status** | `git branch -vv` | See all branches |

## 🎯 Golden Rules

### ✅ DO's
- Pull from `nwl` daily
- Test before pushing
- Review others' PRs
- Use commit convention
- Keep PRs small

### ❌ DON'Ts
- Push to `main` directly
- Force push without agreement
- Merge your own PR
- Work on `nwl` directly
- Ignore conflicts

## 🔄 PR Checklist
- [ ] Pulled latest from `nwl`
- [ ] Resolved all conflicts
- [ ] Code tested locally
- [ ] Clear PR description
- [ ] Assigned reviewer
---
*Remember: `nwl` = team's work, always stay synced with it!*
