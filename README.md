

# Git Reset Commit History – KodeKloud Lab

## Task Context / Problem Statement

The Nautilus application development team was working on a Git repository located at:

```
/usr/src/kodekloudrepos/demo
```

This repository was only for testing purposes. One of the developers pushed several temporary test commits, and the team decided to **clean the repository history** by removing those extra commits.

The objective was to:

* Reset the Git history so that **only two commits remain**

  * `initial commit`
  * `add data.txt file`
* Remove all later test commits from both **local and remote history**
* Ensure the working tree is clean
* Push the updated history to the remote repository

---

## Objective

Revert the repository to a previous stable state by pointing **HEAD and the master branch** back to the commit with the message:

```
add data.txt file
```

---

## Steps Performed

### 1. Navigate to the Repository

```bash
cd /usr/src/kodekloudrepos/demo
```

---

### 2. View Commit History

```bash
git log --oneline
```

Identify the commit hash associated with the message:

```
add data.txt file
```

Example output:

```
a9c34de test commit
4f8c1ab add data.txt file
e23d9aa initial commit
```

---

### 3. Reset Repository to Target Commit

git reset --hard <commit-hash>
```

Example:

```bash
git reset --hard 4f8c1ab
```

---

### 4. Verify Commit History

```bash
git log --oneline
```

Expected result:

```
---

### 5. Push Changes to Remote Repository

Since history was rewritten, a **force push** is required:

```bash
git push origin master --force
```

---

## Key Concept

* `git reset --hard` rewrites commit history and cleans the working directory.
* Rewriting history requires a **force push** to update the remote repository.

---

## Final Outcome

* Extra test commits removed
* Repository history reduced to two valid commits
* HEAD correctly points to `add data.txt file`
* Remote repository successfully updated

---

This completes the task and ensures the repository is clean and aligned with the required commit history.

Only two commits should remain.

```
4f8c1ab add data.txt file
e23d9aa initial commit

5. Push Changes to Remote Repository

Since history was rewritten, a force push is required:

git push origin master --force

Key Concept

git reset --hard rewrites commit history and cleans the working directory.

Rewriting history requires a force push to update the remote repository.

Final Outcome

Extra test commits removed

Repository history reduced to two valid commits

HEAD correctly points to add data.txt file

Remote repository successfully updated
