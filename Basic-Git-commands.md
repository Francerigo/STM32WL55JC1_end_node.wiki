# How to Commit and Push Changes to a Specific Branch

## 1. Open Git Bash and Navigate to Your Project Directory
- **Open Git Bash** (Windows) or Terminal (macOS/Linux).
- Navigate to your project directory:
`cd C:/Users/your_user/git/your_folder`

## 2. Check and Switch Branches
- **Check your current branch**:

`git branch`

  The active branch is marked with an asterisk (*).

- **Switch to an existing branch**:
`git checkout branch-name`
Be careful because, if you are looking to your local git folder, whenever you switch branch, also the local folder will visualize only the files present in the branch you are in. Therefore, if you are in a certain branch, you can modify the files in it without affecting the other branches.
Moreover, do not keep locally the git folder open in windows, because otherwise, whenever you move between branches, windows is not able to correctly update what you are seeing inside it. Keep it closed locally, and just work with the terminal! Also, to be sure collisions are avoided, in STM32CubeIDE, keep closed the project you are not working on (right click -> delete, before changing branch) as indeed whenever you change branch, the project kind of disappears from local memory, and STM32CubeIDE is not able to track it. Whenever reopening a project after moving to the branch it is in, simply it will reappear in the git initialized folder, and you may reopen in in STM32CubeIDE through File -> Open Projects from File System... -> Directory -> <select you project directory>

- **Create and switch to a new branch**:
`git checkout -b new-branch-name`

## 3. Add Your Changes to the Local Repository
- **Review modified/untracked files**:

`git status`

- **To track all modified files**:

`git add .`

- **To add a specific file**:

`git add path/to/file`


## 4. Create a Commit
- **Commit your changes with a descriptive message**:

`git commit -m "Describe the changes you made"`

## 5. Push Your Changes to the Remote Repository
- **Ensure you are on the correct branch, then push**:

`git push origin branch-name`

## 6. If You Encounter an Error "Updates were rejected because the remote contains work that you do not have locally"
### Steps to Resolve

### 1. Fetch Remote Changes
Update your local reference of the remote repository without modifying your working directory:

`git fetch origin`

### 2. Integrate Remote Changes
You have two options to integrate remote changes into your local branch:

#### Option A: Merge Remote Changes
This method creates a merge commit if there are differences:

`git pull origin <branch-name>`

#### Option B: Rebase Your Local Changes
This method applies your local commits on top of the remote branch, resulting in a linear history:

`git pull --rebase origin <branch-name>`

### 3. Resolve Conflicts (If Any)
If conflicts occur during the merge or rebase, follow these steps:

- Open the conflicting files: Manually edit the files to resolve differences.
- Stage the resolved files:

`git add <file-name>`

Continue the process:
- If using rebase:
`git rebase --continue`
- If using merge, complete the merge commit:
`git commit`


### 4. Push Your Changes
After integrating the remote changes and resolving any conflicts, push your updated branch:

`git push origin <branch-name>`



