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

## Quick Reference Card

| When | Commands |
|------|----------|
| **Start work** | `git checkout <branch>` → `git fetch` → `git pull` → `git pull origin nwlL` |
| **Save work** | `git add .` → `git commit -m "message"` → `git push origin <branch>` |
| **Before PR** | `git merge origin/NWL` → `git push origin <branch>` → Create PR on GitHub |
| **After PR merged** | `git fetch origin` → `git merge origin/NWL` |

---

## Important Rules

✅ **Always sync with NWL before starting work**  
✅ **Always sync with NWL before creating a PR**  
✅ **Write clear commit messages**  
✅ **Test your code before pushing**  
❌ **Never push directly to main**  
❌ **Never force push** (`git push -f`)