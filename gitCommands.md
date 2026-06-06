# Git Commands Documentation

## 1. Initialize Git Repository

> Command

```bash
git init
```

> Purpose

Creates a new Git repository in the current folder.

> Example

```bash
mkdir my-project
cd my-project
git init
```

> Output

Creates a hidden `.git` folder.

## 2. Add Files to Staging Area

> Command

```bash
git add .
```

> Purpose

Adds all modified and new files to the staging area.

> Example

```bash
git add index.html
git add index.html style.css
```

## 3. Check Repository Status

> Command

```bash
git status
```

> Purpose

Shows:

- Modified files
- Untracked files
- Staged files
- Current branch

> Example of Output

```bash
On branch master

Changes to be committed:
    modified: app.js
```

## 4. Commit Changes

> Command

```bash
git commit -m "Added login page"
```

> Purpose

Creates a snapshot of staged changes.

> Example

```bash
git commit -m "Initial Commit"
```

## 5. Push Code to Remote Repository

> Command

```bash
git push
```

> Purpose

Uploads local commits to GitHub.

> Example

```bash
git push origin master
git push origin main
```

## 6. Create Branch

> Command

```bash
git branch about
git switch -c about
```

> Purpose

Creates a new branch named `about`. Creates a new branch and immediately switches to it.

> Output

```bash
* master
  about
```

`*` indicates current branch.

## 7. Switch Branch

> Command

```bash
git checkout about
git switch about
```

> Purpose

Moves to the `about` branch.

> Switch Back

```bash
git checkout master
```

## 8. Delete Branch

> Safe Delete

```bash
git branch -d about
```

Deletes only if merged.

> Force Delete

```bash
git branch -D about
```

Deletes even if not merged.

## 9. View Commit History

> Command

```bash
git log
```

> Purpose

Shows complete commit history.

> One Line Format

```bash
git log --oneline
```

```bash
b954e90 Added Contact Page
9e5a7c7 Updated About Page
```

> Graph View

```bash
git log --all --oneline --graph
```

```bash
* b954e90 Merge branch 'contact'
|\
| * 24ea63e Update Contact
* | 9e5a7c7 Update About
|/
* a123456 Initial Commit
```

## 10. Add Remote Repository

> Command

```bash
git remote add origin https://github.com/user/repo.git
```

> Purpose

Connects local repository with GitHub repository.

> Verify

```bash
git remote -v
```

## 11. Push First Time

> Command

```bash
git push -u origin main
```

> Purpose

Pushes branch and sets upstream tracking.

> After this

```bash
git push
```

## 12. Merge Branches

> Example
> Currently on:

```bash
master
```

Merge about branch:

```bash
git merge about
```

> Purpose

Brings all changes from `about` branch into current branch.

## 13. Git Reset

> Purpose

Used to move HEAD backward.

Soft Reset

> Command

```bash
git reset --soft HEAD~1
```

Mixed Reset (Default)

> Command

```bash
git reset --mixed HEAD~1
OR
git reset HEAD~1
```

Hard Reset

- ⚠️ Dangerous: Data loss possible.

> Command

```bash
git reset --hard HEAD~1
```

## 14. Reflog

> Command

```bash
git reflog
```

> Purpose

Shows every movement of HEAD. Useful for recovering lost commits.

> Example

```bash
a12bc34 HEAD@{0}: commit: Login Page
b45cd67 HEAD@{1}: reset: moving to HEAD~1
```

## 15. Reset to Specific Reflog Entry

> Command

```bash
git reset HEAD~3 --hard
```

> Purpose

Moves back 3 commits permanently.

> Recover Lost Commit

```bash
git reflog
```

Find commit:

```bash
a123456
```

Restore

```bash
git reset --hard a123456
```

## 16. Revert Commit

> Command

```bash
git revert ea4983e
```

> Purpose

Creates a new commit that reverses changes of commit `ea4983e`.

> Difference

| Reset           | Revert              |
| --------------- | ------------------- |
| Removes history | Preserves history   |
| Dangerous       | Safe                |
| Local changes   | Shared repositories |

Use `revert` when code is already pushed.

## 16. The Merge

> Command

```bash
git merge --abort
```

> Purpose

Cancels an ongoing merge and restores the repository to the state before the merge started.

> Example

```bash
git checkout master
git merge about
```

Conflict occurs:

```bash
Auto-merging app.js
CONFLICT (content): Merge conflict in app.js
Automatic merge failed.
```

Cancel merge:

```bash
git merge --abort
```

## 17. Merge Conflict

A conflict occurs when Git cannot decide which changes to keep.

> Example

master branch

```js
const name = "Hardik";
```

about branch

```js
const name = "John";
```

When merged

```js
git merge about
```

Git doesn't know which value to keep.

## **Check Conflict Files**

> Command

```bash
git status
```

> Output

```bash
both modified: app.js
```

## **View Conflict Markers**

Open file

```js
<<<<<<< HEAD
const name = "Hardik";
=======
const name = "John";
>>>>>>> about
```

> Meaning

```
<<<<<<< HEAD
Current branch code

=======
Incoming branch code

>>>>>>>> about
```

## **Resolve Conflict Manually**

Keep current:

```bash
const name = "Hardik";
```

Keep incoming:

```bash
const name = "John";
```

Keep both:

```bash
const name1 = "Hardik";
const name2 = "John";
```

Then:

```bash
git add app.js
git commit
```

## 18. Git Stash

> Command

```bash
git stash -m "Login Page Changes"
```

> Purpose

Saves your current uncommitted changes temporarily without creating a commit.

Useful when:

- You need to switch branches quickly.
- Your work is incomplete.
- You want a clean working directory.

> Example

```bash
git stash -m "Navbar Fix"
```

> Verify

```bash
git stash list
```

Output

```bash
stash@{0}: On master: Navbar Fix
```

**View All Stashes**

> Command

```bash
git stash list
```

> Purpose

Shows all saved stashes.

> Example of Output

```bash
stash@{0}: On master: Navbar Fix
stash@{1}: On about: Footer Design
stash@{2}: On contact: Bug Fix
```

**Apply Stash**

> Command

```bash
git stash apply stash@{1}
```

> Purpose

Restores stash changes without deleting the stash.

> Example

```bash
git stash apply stash@{0}
```

Result

- Changes restored.
- Stash remains in stash list.

Check:

```bash
git stash list
```

Still exists.

**Apply and Remove Stash**

> Command

```bash
git stash pop
```

> Purpose

Restores latest stash and removes it from stash list.

> Example

```bash
git stash pop
```

**Delete Specific Stash**

> Command

```bash
git stash drop stash@{1}
```

> Purpose

Removes a specific stash.

> Example

```bash
git stash drop stash@{0}
```

Output:

```bash
Dropped stash@{0}
```

**Delete All Stashes**

> Command

```bash
git stash clear
```

> Purpose

Removes every stash permanently.

⚠️ Cannot be undone easily.

## 19. Git Stash

> Command

```bash
git add . && git commit -m "Updated Navbar" && git push
```

> Purpose

Performs three operations sequentially:

```bash
git add .
git commit -m "Updated Navbar"
git push
```

> Meaning of `&&`

Next command runs only if previous command succeeds.

## 20. Cherry Pick Commit

> Command

```bash
git cherry-pick ffe45ff
```

> Purpose

Copies a specific commit from another branch and creates a new commit in the current branch.

---

> Example

**Branch Structure**

```bash
master
|
A---B

about
|
A---B---C
```

Commit C:

```bash
ffe45ff
```

Move to master:

```bash
git checkout master
```

Copy commit:

```bash
git cherry-pick ffe45ff
```

Result:

```bash
master
|
A---B---D
```

D contains same changes as C but gets a new commit hash.

When Used

- Copy bug fixes.
- Copy one feature.
- Avoid full merge.

# 21. Remove File/Folder from Git Tracking

**Remove File from Tracking**

> Command

```bash
git rm --cached style.css
```

> Purpose

Stops Git from tracking a file but keeps it on your computer.

> Example

Add to .gitignore

```bash
style.css

```

Then:

```bash
git rm --cached style.css
git commit -m "Ignore style.css"
git push

```

File remains locally.

**Remove Folder from Tracking**

> Command

```bash
git rm -r --cached node_modules
```

> Purpose

Stops tracking an entire directory.

> Example

```bash
git rm -r --cached node_modules
```

Add:

```bash
node_modules/
```

Commit:

```bash
git commit -m "Ignore node_modules"
```

---

## Extra Important Commands

**Clone Repository**

```bash
git clone https://github.com/user/repo.git
```

Downloads existing repository.

---

**Pull Latest Changes**

```bash
git pull
```

Equivalent to:

```bash
git fetch
git merge
```

---

**Fetch Latest Changes**

```bash
git fetch
```

Downloads changes but doesn't merge.

---

**Rename Branch**

```bash
git branch -m old-name new-name
```

Example:

```bash
git branch -m master main
```

---

**Show Branches**

Local

```bash
git branch
```

Remote

```bash
git branch -r
```

All

```bash
git branch -a
```
