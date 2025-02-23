## Introduction to Git

Git is a **distributed version control system** designed for speed, efficiency, and seamless collaboration. It allows multiple developers to work on a project simultaneously, tracking changes and merging contributions without conflicts.  

### 🔍 Before Git: The Need for a Better System  

Before Git, developers relied on **centralized version control systems** (CVCS) like Subversion (SVN) and CVS. These systems depended on a single central server, meaning:  

- 🛑 A server failure could halt all development.  
- 🌐 Developers needed an internet connection to access version history.  
- 📏 Scaling was difficult for large projects.  

### 🚀 The Birth of Git  

In **2005**, **Linus Torvalds**, the creator of Linux, developed Git to overcome these limitations. Unlike CVCS, Git is:  

✔ **Distributed** – Every developer has a complete copy of the repository, enabling offline work.  
⚡ **Fast & Scalable** – Optimized for large projects with efficient branching and merging.  
🔒 **Secure** – Uses SHA-1 hashing to ensure data integrity.  

### 🌍 Git’s Impact on Modern Development  

Since its release, Git has become the **industry standard** for version control, powering platforms like **GitHub, GitLab, and Bitbucket**. Its flexibility extends beyond software development, now widely used in research, content management, and data science.  

💡 Whether you're working solo or collaborating in a team, Git provides a reliable and powerful way to track changes, experiment freely, and manage code efficiently.

#### ℹ️ Sources: [1](https://www.geeksforgeeks.org/what-is-git-version-control/), [2](https://www.atlassian.com/git), chatGPT

## Key Concepts

## Branching

## Rebasing Merging

## Commands
The commands listed below form the backbone of everyday Git operations and are essential for both beginners and experienced

### Repository Setup & Cloning
- **`git init`**  
  Initializes a new Git repository in the current directory.

- **`git clone [repository URL]`**  
  Creates a local copy of a remote repository.

### Staging & Committing
- **`git status`**  
  Displays the state of the working directory and staging area, showing which changes are staged, unstaged, or untracked. Important before making any changes in both to remote and the local repositories.

- **`git add [file]`**  
  Adds changes in the specified file(s) to the staging area. Use `git add .` to stage all changes. Essentially, it tells Git which changes you want to include in your next commit. Before making any specific commits, the changes should be added. 

- **`git commit -m "commit message"`**  
  Records the staged changes in the repository with a descriptive message. After the files have been added before pushing the changes you should commit your changes and add a descriptive message so other developers can understand the commit's content. 
### Branching & Merging

- **`git branch`**  
  Lists all local branches. Also used to create a new branch (e.g., `git branch feature-branch`).

- **`git checkout [branch name or commit]`**  
  Switches to a specified branch or commit. Can also be used to restore files from a commit.

- **`git merge [branch name]`**  
  Merges changes from the specified branch into the current branch.

### Remote Operations
- **`git remote`**  
  Lists remote connections, useful for managing remote repository references. It is always a good practice to check which remote connection you are working on before adding, committing, pushing or pulling anything.

- **`git pull`**  
  Fetches changes from the remote repository and automatically merges them into the current branch. If something has been changed in the remote repository, in order with the new version of the repository you should pull the changes.

- **`git push`**  
  Sends local commits to a remote repository, updating it with your changes. This will apply the committed changes in your local repository to the remote repository.

### Inspection & History
- **`git log`**  
  Displays the commit history for the repository, making it easy to track changes and review commit messages.

- **`git diff`**  
  Shows the differences between various commits, the staging area, and the working directory.

### Advanced Git Commands

#### Stashing Changes
- **`git stash`**  
  Temporarily saves changes that are not yet ready to be committed. This is especially useful when you need to switch branches or work on a different task without committing incomplete changes.

- **`git stash pop`**  
  Applies the most recent stashed changes and removes them from the stash list.

#### Rewriting History
- **`git reset [commit]`**  
  Resets the current branch to a specified commit. Use with caution, as it can alter history.
  
- **`git revert [commit]`**  
  Creates a new commit that undoes changes made in a specified commit.

- **`git rebase [branch]`**  
  Moves or combines commits to a new base commit, streamlining a series of commits.

#### Working with Tags

Git tag is a reference that points to a specific commit in your repository’s history. It’s commonly used to mark important milestones, like release points, so you can easily identify and refer back to those versions later.

- **`git tag`**  
  Lists all tags in the repository.
  
- **`git tag [tag name]`**  
  Creates a new tag at the current commit (or specified commit if provided).

### Other Useful Commands
- **`git fetch`**  
  Downloads objects and refs from another repository without merging them, allowing you to review changes before integrating.
  
- **`git cherry-pick [commit]`**  
  Applies the changes introduced by an existing commit on the current branch.

- **`git blame [file]`**  
  Shows what revision and author last modified each line of a file, useful for identifying the origin of a change.

- **`git show [commit]`**  
  Displays details about a specific commit, including the diff of changes.

- **`git rm [file]`**  
  Removes a file from the working directory and stages the removal for commit.

- **`git mv [old file] [new file]`**  
  Moves or renames a file, staging the change for commit.

- **`git bisect`**  
  Helps identify the commit that introduced a bug by using a binary search algorithm.


## Best Practices

## Conclusion