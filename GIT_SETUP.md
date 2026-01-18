# Git Setup Guide

## Initial Setup (Keith - First Time)

### 1. Initialize Git Repository
```bash
cd c:\Users\ksank\training\data_lake_project
git init
git add .
git commit -m "Initial project structure for Data Lake Implementation"
```

### 2. Create GitHub Repository
1. Go to https://github.com/new
2. Repository name: `data-lake-retail-project` (or your choice)
3. Description: "Data Lake Implementation for XYZ Retail - DE Academy Assignment"
4. **Keep it Private** (assignment work)
5. **Don't** initialize with README (you already have one)
6. Click "Create repository"

### 3. Connect Local to GitHub
```bash
# Replace YOUR-USERNAME with your GitHub username
git remote add origin https://github.com/YOUR-USERNAME/data-lake-retail-project.git
git branch -M main
git push -u origin main
```

### 4. Invite Basher as Collaborator
1. Go to your repo on GitHub
2. Click **Settings** → **Collaborators**
3. Click **Add people**
4. Enter Basher's GitHub username or email
5. Basher will receive an invitation email

---

## Basher's Setup (First Time)

### 1. Accept Invitation
- Check email and accept the collaboration invitation

### 2. Clone Repository
```bash
cd /path/to/your/workspace
git clone https://github.com/YOUR-USERNAME/data-lake-retail-project.git
cd data-lake-retail-project
```

---

## Daily Workflow (Both of You)

### Before Starting Work
```bash
# Always pull latest changes first
git pull origin main
```

### After Making Changes
```bash
# See what you changed
git status

# Add your changes
git add .

# Commit with a clear message
git commit -m "Add architecture design for ingestion layer"

# Push to GitHub
git push origin main
```

### Good Commit Messages
✅ "Document S3 bucket structure in architecture/design.md"  
✅ "Add Phase 1 ingestion pipeline tasks"  
✅ "Update meeting notes with tech stack decisions"  
❌ "updates"  
❌ "stuff"

---

## What Gets Synced?

### ✅ Synced to GitHub:
- All documentation (`.md` files)
- Architecture diagrams
- Scripts and code
- Meeting notes
- README files

### ❌ NOT Synced (via `.gitignore`):
- CSV files in `tracking/` folder
- Any `.csv` files

**Why?** The Google Sheet is your source of truth for tracking. No need to duplicate it in Git.

---

## Collaboration Tips

### Avoid Conflicts
1. **Pull before you start** working
2. **Push frequently** (don't wait days)
3. **Communicate** - Let each other know what files you're editing

### If You Get a Conflict
```bash
# Pull the latest
git pull origin main

# Git will mark conflicts in the file
# Open the file and resolve the conflict
# Look for <<<<<<< and >>>>>>> markers

# After fixing, add and commit
git add .
git commit -m "Resolve merge conflict in design.md"
git push origin main
```

### Working on Different Files = No Conflicts
- Keith works on `architecture/design.md`
- Basher works on `docs/data_sources.md`
- Both push → No conflict! ✅

---

## Quick Reference

```bash
# Check status
git status

# Pull latest changes
git pull origin main

# Add all changes
git add .

# Commit
git commit -m "Your message here"

# Push
git push origin main

# See commit history
git log --oneline

# Undo last commit (keep changes)
git reset --soft HEAD~1
```

---

## Project Tracking Workflow

**Google Sheet** (Real-time collaboration):
- Time keeping
- Project status
- Contributions

**GitHub** (Version controlled):
- Documentation
- Architecture
- Code
- Meeting notes

Both of you can update either at any time!
