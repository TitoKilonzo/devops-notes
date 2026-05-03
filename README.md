# 🐙 Git & GitHub — Complete Beginner's Guide

> A structured, beginner-friendly reference covering Git fundamentals, branching strategies, merge conflicts, and the complete Git workflow. Perfect for students and developers getting started with version control.

---

## 📚 Table of Contents

1. [What is Git?](#1-what-is-git)
2. [Why Do We Need Git?](#2-why-do-we-need-git)
3. [What is GitHub?](#3-what-is-github)
4. [Git vs GitHub](#4-git-vs-github)
5. [Important Git Commands](#5-important-git-commands)
6. [Git Branching](#6-git-branching)
7. [Branching Strategy — Why Use It?](#7-branching-strategy--why-use-it)
8. [Basic Branching Workflow](#8-basic-branching-workflow)
9. [Common Branch Types](#9-common-branch-types)
10. [What is a Merge Conflict?](#10-what-is-a-merge-conflict)
11. [How to Resolve a Merge Conflict](#11-how-to-resolve-a-merge-conflict)
12. [Pull Request (PR) Workflow](#12-pull-request-pr-workflow)
13. [Complete Git Workflow (Start to End)](#13-complete-git-workflow-start-to-end)
14. [Quick Command Reference](#14-quick-command-reference)

---

## 1. What is Git?

Git is a **version control system** that helps you track every change you make in your code.

- Whenever you update your code, Git **saves that change** as a version.
- At any point, you can go back to an **older version** if something breaks.
- In simple words, Git keeps the **full history** of your project.

```
code.txt  →  commit  →  v1  →  v2  →  v3  →  ...
(current)
```

---

## 2. Why Do We Need Git?

Without Git, managing code becomes **very difficult**:

| Problem | Without Git |
|---|---|
| Something breaks | No easy way to go back |
| Team collaboration | Changes can overwrite each other |
| Version tracking | No history of what changed |

✅ **Git solves these problems** by tracking changes, managing versions, and handling teamwork.

---

## 3. What is GitHub?

GitHub is a **cloud platform** where you store your Git repositories online.

- ☁️ Upload your local code and access it from **anywhere**
- 👥 Helps multiple people **collaborate** on the same project
- 🔁 Features like **pull requests** and **code reviews** make teamwork easier

```
Your Computer (Local)  ←— push / pull —→  GitHub (Cloud)
```

---

## 4. Git vs GitHub

| | Git | GitHub |
|---|---|---|
| **Type** | A tool | A platform |
| **Runs on** | Your local machine | The internet |
| **Used for** | Managing code, tracking changes & versions | Storing, sharing, and collaborating on code |
| **Works** | Offline | Online |

> 💡 **In Simple Words:** Git is like the *engine* of a car, and GitHub is like the *cloud storage and collaboration system*.

---

## 5. Important Git Commands

Git commands help you **track changes**, **save your work**, and **collaborate** with others.

### 🔧 Basic Commands

| Command | Description |
|---|---|
| `git init` | Initializes a new Git repository in your project |
| `git add <file>` | Adds file changes to the staging area |
| `git commit -m "message"` | Saves your changes permanently with a message |
| `git push origin <branch>` | Uploads your changes from local to remote repository |
| `git pull origin <branch>` | Downloads changes from remote repository and updates local code |

### 🌿 Branch Commands

| Command | Description |
|---|---|
| `git branch` | Lists all the branches in your repository |
| `git branch <branch_name>` | Creates a new branch |
| `git checkout <branch_name>` | Switches to the specified branch |
| `git merge <branch_name>` | Merges the specified branch into your current branch |

### 🔍 Inspection & History

| Command | Description |
|---|---|
| `git status` | Shows the current status of your repository |
| `git log` | Shows the commit history of your project |
| `git diff` | Shows the changes between commits, files, or branches |
| `git tag <tag_name>` | Creates a tag for a specific commit (like a version) |
| `git remote -v` | Shows the remote repositories connected to your project |

### ↩️ Undo Commands

| Command | Description |
|---|---|
| `git reset <file>` | Unstages the file (removes from staging area) |
| `git reset --hard <commit_id>` | Resets your project to a specific commit *(Use carefully!)* |

---

## 6. Git Branching

Git branching allows you to create **separate lines of development** for different work.

- Helps multiple developers work on features, fix bugs, and test changes **without affecting the main code**
- Once the work is complete and tested, it can be **merged** into the main branch

```
Main Branch:     ●───●───────●───●── ...
                  \         /
Feature Branch 1:  ●───●───●

                          \         /
Feature Branch 2:          ●───●───●
```

---

## 7. Branching Strategy — Why Use It?

| Benefit | Description |
|---|---|
| 🛡️ **Keeps main code safe** | Stable code always stays in the main branch |
| 👥 **Multiple people can work together** | Everyone can work on their own branch |
| 🔍 **Easy to test changes** | We can test features or fixes before merging |
| ⏪ **Easy to go back** | If something goes wrong, we can go back to a previous version easily |

---

## 8. Basic Branching Workflow

1. **Create a new branch** — Create a feature branch from the main branch
2. **Work on your branch** — Make changes and write your code in that branch
3. **Commit and push** — Commit your changes and push the branch to remote
4. **Create Pull Request** — Open a pull request to merge your changes
5. **Code Review** — Team reviews your code and gives feedback
6. **Merge into Main** — Once approved, the branch is merged into main

---

## 9. Common Branch Types

| Branch | Name | Purpose |
|---|---|---|
| `main` | **Main Branch** | Contains the stable, production-ready code |
| `develop` | **Develop Branch** | Used to combine features before release |
| `feature/*` | **Feature Branch** | Used to develop a new feature or update |
| `hotfix/*` | **Hotfix Branch** | Used to quickly fix critical issues in production |
| `release/*` | **Release Branch** | Used to prepare a new release for production |

> 💡 Branching strategy helps you work **safely**, **collaborate** better, and deliver **quality code**.

---

## 10. What is a Merge Conflict?

A merge conflict happens when Git **can't automatically merge changes** because the same part of a file was changed in different ways.

**Why does it happen?**
- Two or more people edit the **same lines** in a file
- Then try to merge their changes

**Example — what a conflict looks like in a file:**

```
7  This is line 7
8  This is line 8
9  This is line 9
10 <<<<<<< HEAD
   This is your change
   =======
   This is friend's change
   >>>>>>> branch-name
11 This is line 11
```

> 💡 **Key Point:** Merge conflicts are normal. They just mean Git needs your help to decide.

---

## 11. How to Resolve a Merge Conflict

1. Git will **mark the conflicted file** — you'll see `<<<<<<<`, `=======`, and `>>>>>>>` in the file
2. **Open the file** and look at both changes carefully — keep the correct content
3. **Remove the conflict markers** (`<<<<<<<`, `=======`, `>>>>>>>`)
4. **Save the file**
5. **Add the resolved file:**
   ```bash
   git add <file>
   ```
6. **Commit the changes:**
   ```bash
   git commit -m "Resolved conflict"
   ```

> 🧠 **Remember:** You are telling Git, *"I have resolved this. You can continue."*

---

## 12. Pull Request (PR) Workflow

A **Pull Request** is a way to propose your changes and review them before merging into the main branch.

```
1. Create Branch      2. Push Changes        3. Create PR
   (new feature)  →   (push to GitHub)  →   (open PR)

4. Code Review        5. Approve             6. Merge
   (team reviews) →   (PR is approved)  →   (merged to main)
```

**Why use PRs?**
- ✅ Keeps code quality high
- ✅ Team collaboration becomes easy
- ✅ Reduces bugs and improves code reliability

---

## 13. Complete Git Workflow (Start to End)

```bash
# Step 1 — Clone the repository from remote
git clone <repo_url>

# Step 2 — Create and switch to a new branch
git checkout -b <branch>

# Step 3 — Make changes
# (Update files in your code)

# Step 4 — Add changes to staging area
git add .

# Step 5 — Commit your changes
git commit -m "message"

# Step 6 — Push your branch to remote
git push -u origin <branch>

# Step 7 — Create Pull Request
# (Open PR on GitHub and get it reviewed)

# Step 8 — Merge to Main
# (Once approved, merge into main branch — your changes go live! 🎉)
```

> 💡 **Tip:** Always pull the latest changes before starting your work. It saves you from many conflicts!
> ```bash
> git pull origin main
> ```

---

## 14. Quick Command Reference

| Task | Command |
|---|---|
| Start a new repo | `git init` |
| Add files | `git add <file>` |
| Save changes | `git commit -m "message"` |
| Push changes | `git push origin <branch>` |
| Pull changes | `git pull origin <branch>` |
| Create branch | `git branch <branch_name>` |
| Switch branch | `git checkout <branch_name>` |
| Merge branch | `git merge <branch_name>` |
| Check status | `git status` |
| View history | `git log` |

---

> ⭐ **Remember:** Commit your work often, write meaningful messages, and always **pull** before you **push**.

---

*Credits: Infographics by [devopsvibez](https://devopsvibez.com) — compiled into README format for educational use.*
