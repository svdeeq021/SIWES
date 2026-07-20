# Part 1: Getting Started
### 1. What is Git? (0:00:35)
 * **Definition:** Git is a **Distributed Version Control System (DVCS)**.
 * **How it works:** Every developer has a complete copy of the project history on their local machine, rather than relying on a single central server.
 * **Why use it:**
   * Keep track of code history (snapshots).
   * Easily revert to older states if something breaks.
   * Work collaboratively with team members on separate features without overwriting each other's work.
### 2. Installing Git (0:06:11)
 * **Windows:** Download the installer from the official website (git-scm.com). Run the installer and use the default options.
 * **Mac:** Install via Homebrew using brew install git, or simply type git in your Terminal to prompt macOS to install the Xcode Command Line Tools.
 * Verification command:
   ```bash
   git --version
   
   ```
### 3. Configuring Git (0:07:38)
You must tell Git who you are so your commits are correctly attributed.
 * **Set Name & Email globally:**
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   
   ```
 * **Set Default Text Editor (e.g., VS Code):**
   ```bash
   git config --global core.editor "code --wait"
   
   ```
   *(The --wait flag tells Git to wait until you close the VS Code window before proceeding.)*
 * **Set Line Ending Configurations:**
   * **Windows** (converts LF to CRLF on checkout, and back to LF on commit):
     ```bash
     git config --global core.autocrlf true
     
     ```
   * **Mac/Linux** (only uses LF):
     ```bash
     git config --global core.autocrlf input
     
     ```
 * **View Your Configuration Settings:**
   ```bash
   git config --global --list
   # Or to open the actual config file in your text editor:
   git config --global -e
   
   ```
### 4. Getting Help (0:12:43)
If you need documentation on any Git command, use:
```bash
git help <command>
# Example: git help config

```
# Part 2: Creating Snapshots (The Basics)
### 1. Initializing a Repository (0:14:38)
To start tracking a project, open your terminal inside the project directory and run:
```bash
git init

```
This creates a hidden .git folder in your project directory. This folder contains all the metadata, history, and databases that Git uses to manage your project. **Do not delete or modify this directory.**
### 2. The Git Architecture & Workflow (0:17:10)
Mosh explains that Git does not track changes dynamically line-by-line; instead, it takes **snapshots**. There are three main states/areas in a Git project:
 1. **Working Directory:** Where you modify, add, or delete your project files. These changes are untracked or unstaged.
 2. **Staging Area (Index):** A middle ground/index. It acts as a draft where you bundle selected changes together before locking them in.
 3. **Local Repository:** The final storage area inside your .git folder where Git saves your snapshots permanently as **commits**.
### 3. Staging Files (0:21:46)
To move files from your working directory into the staging area:
 * **Stage a specific file:**
   ```bash
   git add main.js
   
   ```
 * **Stage all changes** (new, modified, or deleted files):
   ```bash
   git add .
   
   ```
 * **Check the current status** of files in your directory:
   ```bash
   git status
   
   ```
### 4. Committing Changes & Best Practices (0:25:24)
Once your files are staged, you write them to your history with a commit.
```bash
git commit -m "Add initial structure to homepage"

```
#### Commit Best Practices (0:27:37)
 * Keep commits **atomic** (focus on one logical change at a time).
 * Use the **present tense / imperative mood** in commit messages (e.g., "Add feature" instead of "Added feature" or "Adds feature").
 * Start the message with a capital letter and do not end it with a period.
### 5. Skipping the Staging Area (0:30:21)
If you have modified **tracked** files and want to skip running git add, you can stage and commit in one command:
```bash
git commit -am "Update navbar styling"

```
*⚠️ Note: This does **not** work for newly created files (untracked files). You must use git add for those first.*
# Part 3: Intermediate File Operations
### 1. Removing Files (0:31:46)
 * To delete a file from both your hard drive and Git tracking:
   ```bash
   git rm file.txt
   
   ```
 * To delete a file from Git tracking but **keep** it on your local hard drive:
   ```bash
   git rm --cached file.txt
   
   ```
### 2. Renaming or Moving Files (0:33:48)
To rename a file, don't just rename it in your file explorer. Use Git so it tracks the movement:
```bash
git mv old-name.txt new-name.txt

```
### 3. Ignoring Files (0:36:06)
Some files should never be committed (e.g., node_modules, log files, .env API keys, database files). You tell Git to ignore them using a .gitignore file.
 1. Create a file named .gitignore in your root folder.
 2. Open it and write the patterns you want to ignore:
   ```text
   # Ignore all log files
   *.log
   
   # Ignore node_modules directory
   node_modules/
   
   # Ignore local environment variables
   .env
   
   ```
 * **What if a file is already being tracked?** If you add a file to .gitignore that was *already* committed in the past, Git will keep tracking it. You must untrack it first:
   ```bash
   git rm --cached -r <directory_or_file>
   
   ```
# Part 4: Investigating & Comparing Changes
### 1. Short Status (0:42:41)
When your project gets large, git status can be verbose. Use the short status flag:
```bash
git status -s

```
**Status indicators:**
 * ?? — Untracked file.
 * A — Staged file (Added).
 * M — Modified file.
   * If M is on the **left** (green): The change is staged.
   * If M is on the **right** (red): The change is unstaged in the working directory.
### 2. Viewing Staged & Unstaged Changes (0:45:33)
 * To see changes in your working directory that are **not yet staged**:
   ```bash
   git diff
   
   ```
 * To see changes that are **staged** and ready for commit:
   ```bash
   git diff --staged
   # Or: git diff --cached
   
   ```
### 3. Setting Up Visual Diff Tools (0:50:33)
Reading command-line diff output can be tough. Mosh demonstrates setting up VS Code as a visual merge and diff tool:
```bash
git config --global diff.tool vscode
git config --global difftool.vscode.cmd "code --wait --diff \$LOCAL \$REMOTE"

```
To run your visual diff:
```bash
git difftool

```
# Part 5: History & Undoing Mistakes
### 1. Viewing Commit History (0:55:27)
 * **Standard log:**
   ```bash
   git log
   
   ```
 * **One-line summary per commit:**
   ```bash
   git log --oneline
   
   ```
 * **Reverse chronological order** (oldest commits first):
   ```bash
   git log --reverse
   
   ```
### 2. Viewing a Specific Commit (0:57:39)
To see exactly what changed in a specific commit, pass its unique SHA-1 hash (you only need the first 7 characters):
```bash
git show <commit_hash>
# Example: git show a1b2c3d

```
To see just the files changed in that commit without the line-by-line code changes:
```bash
git show --name-status a1b2c3d

```
### 3. Unstaging Files (1:01:37)
If you ran git add on a file by mistake and want to take it out of the staging area without losing your local code changes:
```bash
git restore --staged <file>

```
*(Older Git equivalent: git reset HEAD <file>)*
### 4. Discarding Local Changes (1:04:28)
If you made changes to a file and realized your approach was completely wrong, you can discard all local changes in your working directory and reset the file back to the state of your last commit:
```bash
git restore <file>

```
*(Older Git equivalent: git checkout -- <file>)*
### 5. Restoring a File to a Specific Earlier Version (1:06:17)
If you want to pull a file out of a commit from last week and restore it directly to your working directory:
```bash
git restore --source=<commit_hash> <file>
# Example: git restore --source=a1b2c3d index.html

```
### Mosh's Quick Command Reference
| Command | Purpose |
|---|---|
| git init | Initialize a new local Git repository |
| git status -s | View a clean, short summary of modified files |
| git add <file> | Move changes from working directory to staging area |
| git commit -m "msg" | Save staged snapshot to the local repository history |
| git commit -am "msg" | Stage (tracked files only) and commit in one go |
| git rm --cached <file> | Remove a file from Git tracking but keep it on disk |
| git mv <old> <new> | Rename or move a tracked file safely |
| git diff | View unstaged changes in the working directory |
| git diff --staged | View staged changes waiting to be committed |
| git log --oneline | View history represented as clean, single lines |
| git show <commit> | View detailed modifications inside a specific commit |
| git restore --staged <file> | Unstage a file (keep local modifications) |
| git restore <file> | Completely discard local changes made to a file |
If you'd like to follow along with the visual demonstrations, you can watch the Git Tutorial for Beginners: Learn Git in 1 Hour on YouTube. This video is highly relevant because it matches the exact 1-hour timeline structure and step-by-step terminal examples covered in these notes.


