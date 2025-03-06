# How to Commit and Push Changes to a Specific Branch

## 1. Open Git Bash and Navigate to Your Project Directory

- **Open Git Bash.**
- Navigate to your project directory, which is typically:

`C:\Users\your_user\git\your_folder`

- At the command prompt, you might see the current branch name displayed in blue next to the folder name.

## 2. Check and Switch Branches

- **Check your current branch:**

`git branch`

The branch with an asterisk (*) is the one you’re working on.
- **Switch to an existing branch (if necessary):**

`git checkout branch-name`

- **Or create and switch to a new branch:**

`git checkout -b new-branch-name`


## 3. Add Your Changes to the Local Repository

- **Review modified files:**

`git status`

If you see "Untracked files," it means there are files not yet being tracked by Git.
- **To track all modified files:**

`git add .`

Or, to add a specific file:

`git add path/to/file`


## 4. Create a Commit

- **Commit your changes with a descriptive message:**

`git commit -m "Describe the changes you made"`


## 5. Push Your Changes to the Remote Repository

- **Ensure you are on the correct branch, then push:**

`git push origin branch-name`

Replace `branch-name` with your target branch (e.g., `main`, `master`, or another branch).

This guide will help you integrate your code changes into your GitHub repository efficiently.