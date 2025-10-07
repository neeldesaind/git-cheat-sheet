# **Git Workflow Cheat Sheet – 2 Branches (Main & Develop) with Conflict Handling**

## **Setup (One-time per PC)**

1. **Install Git**

2. **Create GitHub account**

3. **Create a new repository on GitHub**

   * Don’t check **“Add README”** or **.gitignore** to avoid sync issues.

4. **Initialize Git locally**

```bash
git init
```

5. **Configure Git (only once per PC)**

```bash
git config --global user.name "YOUR_NAME"
git config --global user.email test@gmail.com"
```

6. **Add remote repository**

```bash
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY.git
```

---

## **Initial Commit & Push to Main**

```bash
git add .
git commit -m "Initial commit"
git push -u origin main
```

---

## **Create and Push Develop Branch**

```bash
git checkout -b develop
git push -u origin develop
```

---

## **Daily Development Workflow (Develop Branch)**

1. **Switch to develop**

```bash
git checkout develop
```

2. **Pull latest changes**

```bash
git pull origin develop
```

3. **Work on code, add and commit**

```bash
git add .
git commit -m "Describe your changes"
```

4. **Push changes**

```bash
git push origin develop
```

---

## **Merge Develop into Main (After Testing)**

1. Switch to main:

```bash
git checkout main
git pull origin main
```

2. Merge develop:

```bash
git merge develop
```

3. **If merge succeeds automatically**

```bash
git push origin main
```

---

## **Handling Merge Conflicts**

1. **Detect conflicts**

* Git will show:

```
CONFLICT (content): Merge conflict in <file>
Automatic merge failed; fix conflicts and then commit the result.
```

* Check files with conflicts:

```bash
git status
```

2. **Open the conflicted file(s)**

* You will see conflict markers:

```text
<<<<<<< HEAD
your changes in current branch
=======
changes from develop
>>>>>>> develop
```

3. **Resolve conflicts manually**

* Decide which changes to keep or combine both.
* Remove `<<<<<<<`, `=======`, `>>>>>>>` markers.

4. **Mark resolved files**

```bash
git add <file>
```

5. **Complete the merge**

```bash
git commit
```

6. **Push the merged branch**

```bash
git push origin main   # or develop if merging on develop branch
```

7. **Abort a merge (if needed)**

```bash
git merge --abort
```

* Cancels the merge and restores branch to pre-merge state.

---

## **Additional Useful Commands**

### **Check status & history**

```bash
git status
git log --oneline --graph --all
```

### **Undo changes**

```bash
git restore <file>       # discard changes in file
git restore .            # discard all changes
git reset --soft HEAD~1  # undo last commit but keep changes
git reset --hard HEAD~1  # undo last commit completely
```

### **Stash changes**

```bash
git stash       # save current changes
git stash pop   # apply saved changes
git stash list  # see stashed changes
```

### **Sync forks / remote repos**

```bash
git fetch origin
git merge origin/develop
```

### **Rebase (optional, cleaner history)**

```bash
git pull --rebase origin develop
```

### **Quick branch switch**

```bash
git checkout -   # switch to previous branch
```

### **See changes before committing**

```bash
git diff
```

### **Remove remote**

```bash
git remote -v
git remote remove origin
```

### **Delete local Git repository**

```bash
rm -rf .git
```

---

✅ **Tips to Avoid Conflicts:**

* Pull before starting new work: `git pull origin develop`
* Work on **separate feature branches** if possible
* Commit and push **frequently**
* Communicate with team which files are being worked on

---
