# Git Version Control System Report

**Assignment:** Git Version Control System
**Topic:** Git, its main concepts, commands, and applications in software development

---

## Table of Contents

1. [Introduction to Git and Version Control Systems](#1-introduction-to-git-and-version-control-systems)
2. [Installing and Configuring Git](#2-installing-and-configuring-git)
3. [Creating Repositories: `git init` and `git clone`](#3-creating-repositories-git-init-and-git-clone)
4. [Basic Commands: `git add`, `git commit`, `git status`, `git log`](#4-basic-commands)
5. [Working with Branches and Merging](#5-working-with-branches-and-merging)
6. [Handling Merge Conflicts](#6-handling-merge-conflicts)
7. [Working with Remote Repositories (GitHub / GitLab)](#7-working-with-remote-repositories-github--gitlab)
8. [Using `git push`, `git pull`, and `git fetch`](#8-using-git-push-git-pull-and-git-fetch)
9. [Collaborating with Team Members Using Git](#9-collaborating-with-team-members-using-git)
10. [Git Best Practices and Common Mistakes](#10-git-best-practices-and-common-mistakes)
11. [Applications of Git in Software Development](#11-applications-of-git-in-software-development)
12. [Conclusion](#12-conclusion)
13. [Quick Command Cheat Sheet](#quick-command-cheat-sheet)
14. [References](#references)

---

## 1. Introduction to Git and Version Control Systems

### 1.1 What is Version Control?

A **Version Control System (VCS)** is a tool that records changes made to files over time so that you can:

- Recall specific versions later.
- Compare changes between versions.
- See who changed what and when.
- Revert files or the entire project to a previous state.
- Allow many people to work on the same project without overwriting each other's work.

Without version control, developers often end up with files such as `project_final.zip`, `project_final_v2.zip`, `project_final_REAL.zip`, which is error-prone and impossible to manage in teams.

### 1.2 Types of Version Control Systems

| Type | Description | Examples | Weakness |
|---|---|---|---|
| **Local VCS** | Keeps versions in a simple database on one computer. | RCS | No collaboration; one disk failure loses everything. |
| **Centralized VCS (CVCS)** | One central server holds all versions; clients check out files from it. | Subversion (SVN), CVS, Perforce | Single point of failure; needs a network connection for most operations. |
| **Distributed VCS (DVCS)** | Every developer has a **full copy** of the repository including its complete history. | **Git**, Mercurial | Slightly steeper learning curve. |

### 1.3 What is Git?

**Git** is a free, open-source **distributed version control system** created by **Linus Torvalds in 2005** to manage the development of the Linux kernel. It is today the most widely used version control system in the world.

### 1.4 Key Features of Git

- **Distributed:** every clone is a full backup of the project.
- **Fast:** most operations are performed locally.
- **Branching and merging:** branches are cheap and fast to create.
- **Data integrity:** every object is identified by a SHA-1 hash, so history cannot be changed silently.
- **Staging area:** lets you control exactly what goes into each commit.
- **Works offline:** commit, view history, and branch without a network.
- **Free and open source.**

### 1.5 Git vs. GitHub / GitLab

| Git | GitHub / GitLab |
|---|---|
| A **tool** (software) installed on your computer. | **Online services** that host Git repositories. |
| Works locally. | Add collaboration features: pull/merge requests, issues, CI/CD, code review, wikis. |

### 1.6 Core Concepts and Terminology

| Term | Meaning |
|---|---|
| **Repository (repo)** | A project folder tracked by Git, containing the hidden `.git` directory with the full history. |
| **Working Directory** | The files you see and edit on your disk. |
| **Staging Area (Index)** | A holding area where you prepare changes for the next commit. |
| **Commit** | A snapshot of the staged changes with a message, author, and timestamp. |
| **Branch** | A movable pointer to a commit; an independent line of development. |
| **HEAD** | A pointer to the current branch / commit you are working on. |
| **Merge** | Combining the changes of one branch into another. |
| **Remote** | A version of the repository hosted elsewhere (e.g., GitHub). |
| **Clone** | A full copy of a remote repository on your machine. |
| **Tag** | A named label for a specific commit, usually a release (e.g., `v1.0`). |

### 1.7 The Three Areas of Git

Every file in Git moves through three main areas:

```
 Working Directory         Staging Area             Local Repository          Remote Repository
 (edit files)              (index)                  (.git directory)          (GitHub / GitLab)
      |                         |                          |                         |
      |------- git add -------->|                          |                         |
      |                         |------- git commit ------>|                         |
      |                         |                          |------- git push ------->|
      |                         |                          |<------ git fetch -------|
      |<------------------------------ git pull (fetch + merge) ---------------------|
```

### 1.8 The Three States of a File

| State | Meaning |
|---|---|
| **Modified** | The file was changed but not yet staged. |
| **Staged** | The change is marked to go into the next commit. |
| **Committed** | The change is safely stored in the local repository. |

---

## 2. Installing and Configuring Git

### 2.1 Installation

**Windows**

1. Download the installer from <https://git-scm.com/downloads>.
2. Run the installer and keep the default options (or choose your preferred editor).
3. Open **Git Bash** or Command Prompt.

**macOS**

```bash
# Using Homebrew
brew install git

# Or install Xcode command line tools
xcode-select --install
```

**Linux**

```bash
# Debian / Ubuntu
sudo apt update
sudo apt install git

# Fedora
sudo dnf install git

# Arch
sudo pacman -S git
```

**Verify the installation**

```bash
git --version
# Example output: git version 2.43.0
```

### 2.2 Initial Configuration

Git configuration exists at three levels:

| Level | Flag | Applies to | Stored in |
|---|---|---|---|
| **System** | `--system` | All users on the machine | `/etc/gitconfig` |
| **Global** | `--global` | Current user, all repositories | `~/.gitconfig` |
| **Local** | `--local` (default) | Current repository only | `.git/config` |

**Essential setup (do this once)**

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**Useful optional settings**

```bash
# Set default branch name to main
git config --global init.defaultBranch main

# Set your preferred editor
git config --global core.editor "code --wait"

# Enable colored output
git config --global color.ui auto

# Handle line endings (Windows: true, macOS/Linux: input)
git config --global core.autocrlf true

# Create useful shortcuts (aliases)
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --decorate --all"
```

**View configuration**

```bash
git config --list              # all settings
git config user.name           # one setting
git config --global --edit     # open the global config file
```

### 2.3 Setting Up Authentication (SSH Key)

To connect securely to GitHub/GitLab without typing a password each time:

```bash
# 1. Generate an SSH key pair
ssh-keygen -t ed25519 -C "you@example.com"

# 2. Start the ssh-agent and add the key
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# 3. Copy the public key and add it to GitHub/GitLab (Settings > SSH keys)
cat ~/.ssh/id_ed25519.pub

# 4. Test the connection
ssh -T git@github.com
```

---

## 3. Creating Repositories: `git init` and `git clone`

### 3.1 `git init` - Start a New Repository

Turns an existing (or new) folder into a Git repository by creating the hidden `.git` directory.

```bash
mkdir my-project
cd my-project
git init
# Initialized empty Git repository in /path/to/my-project/.git/
```

Useful variations:

```bash
git init my-project            # create folder and initialize in one step
git init --initial-branch=main # choose the first branch name
```

**What is inside `.git`?**

| Item | Purpose |
|---|---|
| `HEAD` | Points to the current branch |
| `config` | Repository-specific configuration |
| `objects/` | Database of all commits, trees, and files |
| `refs/` | Branch and tag pointers |
| `index` | The staging area |

### 3.2 `git clone` - Copy an Existing Repository

Downloads a full copy of a remote repository, including all history and branches.

```bash
# Clone using HTTPS
git clone https://github.com/user/project.git

# Clone using SSH
git clone git@github.com:user/project.git

# Clone into a custom folder name
git clone https://github.com/user/project.git my-folder

# Clone only a specific branch
git clone --branch develop --single-branch https://github.com/user/project.git

# Shallow clone (only the latest commit, much faster for big repos)
git clone --depth 1 https://github.com/user/project.git
```

`git clone` automatically:
1. Creates the project folder.
2. Initializes `.git` inside it.
3. Downloads all data.
4. Adds a remote named **`origin`** pointing to the source URL.
5. Checks out the default branch.

### 3.3 `git init` vs. `git clone`

| | `git init` | `git clone` |
|---|---|---|
| Use when | Starting a **new** project | Getting an **existing** project |
| Creates | Empty repository | Full copy with history |
| Remote configured? | No | Yes (`origin`) |

---

## 4. Basic Commands

### 4.1 `git status` - Check the State of the Repository

Shows which files are modified, staged, or untracked.

```bash
git status
git status -s        # short format
```

Example output:

```
On branch main
Changes to be committed:
        new file:   index.html

Changes not staged for commit:
        modified:   style.css

Untracked files:
        script.js
```

Short format symbols:

| Symbol | Meaning |
|---|---|
| `??` | Untracked file |
| `A` | Added (staged) |
| `M` | Modified |
| `D` | Deleted |

### 4.2 `git add` - Stage Changes

Moves changes from the working directory to the staging area.

```bash
git add index.html          # a single file
git add file1.txt file2.txt # multiple files
git add src/                # a whole folder
git add .                   # everything in the current directory
git add *.css               # all files matching a pattern
git add -p                  # interactively choose parts (hunks) to stage
```

### 4.3 `git commit` - Save a Snapshot

Records the staged changes permanently in the local repository.

```bash
git commit -m "Add login page"            # commit with a message
git commit -am "Fix typo in header"       # stage tracked files and commit
git commit                                # opens the editor for a longer message
git commit --amend -m "Better message"    # rewrite the last commit (local only!)
```

**Good commit message format**

```
Short summary in imperative mood (max ~50 characters)

Optional longer explanation of WHAT and WHY (wrap at ~72 chars).
- Detail 1
- Detail 2
```

Examples: `Add user authentication`, `Fix null pointer in payment module`.

### 4.4 `git log` - View History

```bash
git log                       # full history
git log --oneline             # one line per commit
git log --graph --oneline --all   # visual branch graph
git log -n 5                  # last 5 commits
git log --author="Ahmed"      # filter by author
git log --since="2 weeks ago" # filter by date
git log -p                    # show the changes (diff) in each commit
git log --stat                # show changed files summary
git log -- path/to/file       # history of one file
```

Example output of `git log --oneline`:

```
a1b2c3d Add login page
e4f5a6b Fix navbar bug
9c8d7e6 Initial commit
```

### 4.5 Other Helpful Basic Commands

| Command | Purpose |
|---|---|
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git show <commit>` | Show details of one commit |
| `git restore <file>` | Discard changes in the working directory |
| `git restore --staged <file>` | Unstage a file |
| `git rm <file>` | Delete a file and stage the deletion |
| `git mv old new` | Rename/move a file |
| `git reset --soft HEAD~1` | Undo last commit, keep changes staged |
| `git reset --hard HEAD~1` | Undo last commit and **discard** changes (dangerous) |
| `git revert <commit>` | Create a new commit that undoes another commit (safe for shared history) |
| `git stash` / `git stash pop` | Temporarily shelve uncommitted changes |
| `git tag v1.0` | Mark a release point |

### 4.6 The `.gitignore` File

Tells Git which files **not** to track (build output, secrets, dependencies, OS files).

```gitignore
# Dependencies
node_modules/

# Build output
dist/
*.class

# Environment and secrets
.env

# Logs and OS files
*.log
.DS_Store
Thumbs.db

# IDE settings
.vscode/
.idea/
```

### 4.7 Complete Basic Workflow Example

```bash
mkdir demo && cd demo
git init
echo "# Demo Project" > README.md
git status                 # README.md is untracked
git add README.md
git commit -m "Add README"
echo "Hello" > app.txt
git add .
git commit -m "Add app file"
git log --oneline
```

---

## 5. Working with Branches and Merging

### 5.1 What is a Branch?

A **branch** is a lightweight, movable pointer to a commit. It lets you work on a feature or bug fix **in isolation** without affecting the stable code. The default branch is usually called `main` (older repositories use `master`).

```
              feature/login
                   |
          C4 --- C5
         /
C1 --- C2 --- C3
               |
              main
```

### 5.2 Branch Commands

```bash
git branch                     # list local branches (* marks the current one)
git branch -a                  # list local and remote branches
git branch feature/login       # create a branch
git switch feature/login       # switch to it (modern)
git checkout feature/login     # switch to it (older equivalent)
git switch -c feature/login    # create AND switch in one step
git checkout -b feature/login  # older equivalent of the line above
git branch -m old-name new-name # rename a branch
git branch -d feature/login    # delete a merged branch
git branch -D feature/login    # force-delete an unmerged branch
```

### 5.3 Merging

**Merging** integrates the changes of one branch into the current branch.

```bash
git switch main
git merge feature/login
```

#### Type 1: Fast-Forward Merge

Happens when `main` has not moved since the branch was created. Git simply moves the `main` pointer forward. No new commit is created.

```
Before:   C1 --- C2 (main) --- C3 --- C4 (feature)
After:    C1 --- C2 --- C3 --- C4 (main, feature)
```

#### Type 2: Three-Way Merge (Merge Commit)

Happens when both branches have new commits. Git creates a new **merge commit** with two parents.

```
Before:          C3 --- C4 (feature)
                /
        C1 --- C2 --- C5 (main)

After:           C3 --- C4 (feature)
                /           \
        C1 --- C2 --- C5 --- M (main)
```

```bash
git merge --no-ff feature/login   # force a merge commit even if fast-forward is possible
```

### 5.4 Rebase (Alternative to Merge)

`git rebase` replays your branch's commits on top of another branch, producing a **linear history**.

```bash
git switch feature/login
git rebase main
```

| | Merge | Rebase |
|---|---|---|
| History | Preserves true history with merge commits | Linear, cleaner history |
| Safety | Safe on shared branches | **Never rebase commits already pushed and shared** |
| Use for | Integrating finished features into `main` | Updating your private branch with the latest `main` |

### 5.5 Typical Branching Workflow

```bash
git switch -c feature/search      # 1. create a branch
# ... edit files ...
git add .
git commit -m "Add search feature"  # 2. commit your work
git switch main                   # 3. return to main
git merge feature/search          # 4. merge the feature
git branch -d feature/search      # 5. delete the finished branch
```

### 5.6 Popular Branching Strategies

| Strategy | Description |
|---|---|
| **GitHub Flow** | `main` is always deployable; short-lived feature branches + pull requests. Simple and popular. |
| **Git Flow** | Long-lived `main` and `develop` branches plus `feature/`, `release/`, `hotfix/` branches. Suitable for scheduled releases. |
| **Trunk-Based Development** | Everyone commits to `main` (or very short-lived branches) with heavy automation and feature flags. |

---

## 6. Handling Merge Conflicts

### 6.1 What is a Merge Conflict?

A conflict occurs when Git cannot automatically combine changes, typically when **two branches modify the same lines of the same file**, or one branch deletes a file that the other modified.

### 6.2 How a Conflict Looks

After running `git merge`, Git reports:

```
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

`git status` shows the file under **"Unmerged paths"**, and the file contains **conflict markers**:

```
<<<<<<< HEAD
<h1>Welcome to My Website</h1>
=======
<h1>Welcome to Our Platform</h1>
>>>>>>> feature/new-title
```

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Start of **your** current branch's version |
| `=======` | Separator between the two versions |
| `>>>>>>> feature/new-title` | End of the **incoming** branch's version |

### 6.3 Step-by-Step Resolution

1. **Identify** conflicted files:
   ```bash
   git status
   ```
2. **Open** each file and decide what the final content should be: keep yours, keep theirs, or combine both.
3. **Edit** the file: remove the `<<<<<<<`, `=======`, `>>>>>>>` lines and leave only the final text:
   ```
   <h1>Welcome to Our Website</h1>
   ```
4. **Mark as resolved** by staging the file:
   ```bash
   git add index.html
   ```
5. **Complete** the merge:
   ```bash
   git commit          # Git pre-fills a merge message
   ```

### 6.4 Helpful Commands for Conflicts

```bash
git merge --abort                  # cancel the merge and return to the previous state
git checkout --ours file.txt       # take our version of the file
git checkout --theirs file.txt     # take their version of the file
git mergetool                      # open a visual merge tool
git diff --name-only --diff-filter=U   # list unresolved files
git rebase --abort                 # cancel a rebase in progress
git rebase --continue              # continue after resolving a rebase conflict
```

Visual tools: VS Code (built-in merge editor), IntelliJ IDEA, Meld, KDiff3.

### 6.5 Tips to Avoid Conflicts

- Pull/merge from `main` into your branch **frequently**.
- Keep branches **short-lived** and commits small.
- Communicate with the team about who edits which files.
- Avoid reformatting entire files unnecessarily.
- Use a consistent code formatter across the team.

---

## 7. Working with Remote Repositories (GitHub / GitLab)

### 7.1 What is a Remote Repository?

A **remote repository** is a version of your project hosted on a server, which allows backup, sharing, and collaboration. The most popular hosting platforms:

| Platform | Notes |
|---|---|
| **GitHub** | Largest platform; pull requests, Actions (CI/CD), Issues, Projects. |
| **GitLab** | Built-in CI/CD, merge requests, can be self-hosted. |
| **Bitbucket** | Integrates with Jira and other Atlassian tools. |

### 7.2 Connecting a Local Repository to GitHub

**Step 1 - Create an empty repository** on GitHub (**New repository**), without README if you already have local files.

**Step 2 - Link and push:**

```bash
git remote add origin https://github.com/username/my-project.git
git branch -M main
git push -u origin main
```

`-u` (set upstream) links your local `main` to `origin/main`, so later you can simply run `git push` and `git pull`.

### 7.3 Managing Remotes

```bash
git remote -v                                  # list remotes with URLs
git remote add upstream https://github.com/original/project.git   # add another remote
git remote rename origin github                # rename a remote
git remote set-url origin git@github.com:user/repo.git  # change the URL
git remote remove upstream                     # remove a remote
git remote show origin                         # detailed info
```

### 7.4 HTTPS vs. SSH

| | HTTPS | SSH |
|---|---|---|
| URL format | `https://github.com/user/repo.git` | `git@github.com:user/repo.git` |
| Authentication | Personal Access Token | SSH key pair |
| Setup | Easy | One-time key setup |
| Convenience | Prompts for credentials (can be cached) | Passwordless afterward |

> GitHub no longer accepts account passwords for Git over HTTPS; use a **Personal Access Token** or SSH.

### 7.5 Main Platform Features

| Feature | Description |
|---|---|
| **Pull Request (GitHub) / Merge Request (GitLab)** | Proposes merging a branch, with discussion and review. |
| **Issues** | Track bugs, tasks, and feature requests. |
| **Forks** | Personal copy of someone else's repository on the server. |
| **Code Review** | Comment on specific lines of a proposed change. |
| **CI/CD** | GitHub Actions / GitLab CI automatically build, test, and deploy. |
| **Branch Protection** | Require reviews and passing tests before merging into `main`. |
| **Releases and Tags** | Publish versioned releases. |
| **Wiki and Pages** | Documentation and static site hosting. |

---

## 8. Using `git push`, `git pull`, and `git fetch`

### 8.1 `git push` - Upload Local Commits

Sends your local commits to the remote repository.

```bash
git push origin main                 # push main to origin
git push -u origin feature/login     # push a new branch and set upstream
git push                             # push the current branch (after upstream is set)
git push --tags                      # push all tags
git push origin --delete old-branch  # delete a remote branch
git push --force-with-lease          # safer force push (use rarely, never on shared branches)
```

If someone else pushed first, Git rejects your push (`non-fast-forward`). You must **pull** first, then push again.

### 8.2 `git fetch` - Download Without Merging

Downloads new commits, branches, and tags from the remote but **does not change your working files or current branch**. It updates *remote-tracking branches* such as `origin/main`.

```bash
git fetch                  # fetch from origin
git fetch --all            # fetch from all remotes
git fetch --prune          # also remove references to deleted remote branches

# Inspect what changed before merging
git log main..origin/main --oneline
git diff main origin/main
```

### 8.3 `git pull` - Fetch and Merge

`git pull` = `git fetch` + `git merge` (or rebase). It updates your current branch with remote changes.

```bash
git pull                       # fetch + merge into current branch
git pull origin main           # pull a specific branch
git pull --rebase              # fetch + rebase (keeps history linear)
```

### 8.4 Comparison

| Command | Direction | Changes working files? | Safety |
|---|---|---|---|
| `git push` | Local to Remote | No | Rejected if remote has newer commits |
| `git fetch` | Remote to Local repo (only `origin/*` refs) | **No** | Very safe; always safe to run |
| `git pull` | Remote to Local working branch | **Yes** (merges) | May cause merge conflicts |

### 8.5 Daily Workflow with a Remote

```bash
git pull                     # 1. get the latest changes
git switch -c feature/x      # 2. create a branch
# ... work and commit ...
git push -u origin feature/x # 3. publish the branch
# 4. open a Pull Request on GitHub, get a review, merge
git switch main
git pull                     # 5. update local main
git branch -d feature/x      # 6. clean up
```

---

## 9. Collaborating with Team Members Using Git

### 9.1 Collaboration Models

| Model | How it works | Best for |
|---|---|---|
| **Shared repository** | All team members have write access and work on branches in one repo. | Small teams / companies. |
| **Fork and Pull Request** | Contributors fork the repo, push to their fork, then open a PR to the original. | Open-source projects. |

### 9.2 Shared Repository Workflow (Feature Branch Workflow)

1. **Pull** the latest `main`.
2. **Create** a branch for your task (`feature/...`, `bugfix/...`).
3. **Commit** work in small steps.
4. **Push** the branch to the remote.
5. **Open a Pull Request** with a clear description.
6. **Review:** teammates comment, request changes, or approve.
7. **Automated checks** (tests, linting) run through CI.
8. **Merge** into `main` once approved.
9. **Delete** the branch and pull the updated `main`.

### 9.3 Fork and Pull Request Workflow (Open Source)

```bash
# 1. Fork the repo on GitHub (button), then clone YOUR fork
git clone git@github.com:your-name/project.git
cd project

# 2. Add the original repo as "upstream"
git remote add upstream https://github.com/original-owner/project.git

# 3. Keep your fork up to date
git fetch upstream
git switch main
git merge upstream/main

# 4. Create a branch, work, push to YOUR fork
git switch -c fix/typo
git commit -am "Fix typo in docs"
git push -u origin fix/typo

# 5. Open a Pull Request from your fork's branch to the original repo
```

### 9.4 Code Review Practices

- Keep pull requests **small and focused** (easier to review).
- Write a clear title and description: *what* changed and *why*.
- Link related issues (e.g., `Closes #42`).
- Be respectful and constructive in comments.
- Require at least one approval before merging.
- Run automated tests before review.

### 9.5 Team Roles and Permissions

| Role | Typical permissions |
|---|---|
| **Owner / Admin** | Full control, settings, deletion |
| **Maintainer** | Merge PRs, manage issues, manage branches |
| **Developer / Write** | Push branches, open PRs |
| **Reporter / Read** | View and comment only |

### 9.6 Useful Collaboration Tools

| Tool | Purpose |
|---|---|
| `CODEOWNERS` file | Automatically request review from the right people |
| Pull request templates | Standard structure for PR descriptions |
| Issue labels and milestones | Organize and prioritize work |
| Branch protection rules | Enforce reviews and passing tests |
| `git blame <file>` | See who last changed each line |
| `git shortlog -sn` | Contribution summary per author |
| `git cherry-pick <commit>` | Apply a single commit from another branch |

---

## 10. Git Best Practices and Common Mistakes

### 10.1 Best Practices

1. **Commit early and often** with small, logical, focused changes ("atomic commits").
2. **Write meaningful commit messages** in the imperative mood: *"Add search filter"*, not *"stuff"* or *"fixed things"*.
3. **Use branches** for every feature, bug fix, or experiment. Keep `main` stable and deployable.
4. **Pull before you push** and before starting new work.
5. **Review code** through pull requests before merging.
6. **Use `.gitignore`** from day one to avoid committing build files, dependencies, and secrets.
7. **Never commit secrets** (passwords, API keys, tokens). Use environment variables or secret managers.
8. **Use tags** to mark releases (`v1.0.0`, following Semantic Versioning).
9. **Keep branches short-lived** and delete them after merging.
10. **Protect the main branch** with required reviews and passing CI checks.
11. **Don't rewrite shared history:** avoid `rebase`, `reset --hard`, and `push --force` on commits others already have.
12. **Add a good `README.md`** describing the project, setup, and contribution rules.
13. **Use consistent naming conventions** for branches: `feature/login-page`, `bugfix/crash-on-start`, `hotfix/payment-error`.

### 10.2 Common Mistakes and How to Fix Them

| Mistake | Why it is a problem | Fix / Prevention |
|---|---|---|
| Committing directly to `main` | Breaks stable code, skips review | Use feature branches and pull requests |
| Vague messages like "update" or "fix" | History becomes useless | Write descriptive messages |
| Huge commits mixing many changes | Hard to review and revert | Commit small, single-purpose changes |
| Committing secrets or large binaries | Security risk; repo becomes huge | Use `.gitignore`; rotate leaked secrets; consider Git LFS |
| Forgetting to pull before pushing | Rejected push, avoidable conflicts | `git pull` first |
| Using `git add .` blindly | Stages unwanted files | Check `git status` and `git diff --staged` first |
| Force pushing to a shared branch | Erases teammates' work | Use `--force-with-lease`, or avoid completely |
| Working on the wrong branch | Changes land in the wrong place | Run `git status` / `git branch` before working |
| Leaving long-lived branches | Painful merge conflicts later | Merge often; sync with `main` regularly |
| Not committing `.gitignore` early | Junk files already tracked | Use `git rm --cached <file>` to untrack them |

### 10.3 Common Recovery Recipes

```bash
# Undo changes in a file (not yet staged)
git restore file.txt

# Unstage a file
git restore --staged file.txt

# Fix the last commit message
git commit --amend -m "Corrected message"

# Undo the last commit but keep the changes
git reset --soft HEAD~1

# Safely undo a commit that was already pushed
git revert <commit-hash>

# Recover "lost" commits after a bad reset
git reflog
git reset --hard <hash-from-reflog>

# Stop tracking a file that should have been ignored
git rm --cached secret.env
echo "secret.env" >> .gitignore

# Save unfinished work temporarily
git stash
git stash pop
```

> `git reflog` is a safety net: it records where `HEAD` has been, so most "lost" commits can be recovered for a period of time.

---

## 11. Applications of Git in Software Development

| Application | How Git helps |
|---|---|
| **Team collaboration** | Many developers work in parallel on separate branches and merge safely. |
| **History and auditing** | Every change has an author, date, and message; `git blame` and `git log` trace bugs to their origin. |
| **Bug fixing and rollback** | `git revert` / `git bisect` locate and undo faulty changes quickly. |
| **Feature development** | Experimental features are isolated in branches without risking stable code. |
| **Code review** | Pull/merge requests create a formal review process. |
| **Continuous Integration / Delivery (CI/CD)** | Pushes trigger automated build, test, and deployment pipelines (GitHub Actions, GitLab CI, Jenkins). |
| **Release management** | Tags and release branches mark and maintain versions. |
| **Backup and disaster recovery** | Every clone is a complete backup of the project. |
| **Open-source contribution** | Forks and pull requests let anyone contribute to public projects. |
| **Documentation and non-code files** | Docs, configuration, and infrastructure-as-code are versioned too. |
| **Education and portfolios** | Students and developers showcase work on GitHub. |

---

## 12. Conclusion

Git is the foundation of modern software development. It lets individuals and teams track every change, work on features in isolation through **branches**, safely combine work through **merging**, and collaborate globally through **remote repositories** on platforms like GitHub and GitLab. Mastering the core workflow (`init/clone`, `add`, `commit`, `status`, `log`, `branch`, `merge`, `push`, `pull`, `fetch`), understanding how to **resolve conflicts**, and following **best practices** such as small commits, meaningful messages, code review, and protected branches will make development faster, safer, and more organized.

---

## Quick Command Cheat Sheet

| Task | Command |
|---|---|
| Configure name/email | `git config --global user.name "Name"` / `git config --global user.email "mail"` |
| Start a repository | `git init` |
| Copy a repository | `git clone <url>` |
| Check status | `git status` |
| Stage files | `git add <file>` or `git add .` |
| Commit | `git commit -m "message"` |
| View history | `git log --oneline --graph --all` |
| See differences | `git diff` / `git diff --staged` |
| List / create branch | `git branch` / `git switch -c <name>` |
| Switch branch | `git switch <name>` |
| Merge branch | `git merge <name>` |
| Abort a merge | `git merge --abort` |
| Add a remote | `git remote add origin <url>` |
| Push | `git push -u origin <branch>` |
| Fetch | `git fetch` |
| Pull | `git pull` |
| Stash work | `git stash` / `git stash pop` |
| Undo a pushed commit | `git revert <hash>` |
| Tag a release | `git tag v1.0.0` |

---

## References

- Chacon, S. and Straub, B., *Pro Git* (2nd Edition) - <https://git-scm.com/book>
- Official Git Documentation - <https://git-scm.com/doc>
- GitHub Docs - <https://docs.github.com>
- GitLab Docs - <https://docs.gitlab.com>
- Atlassian Git Tutorials - <https://www.atlassian.com/git/tutorials>
