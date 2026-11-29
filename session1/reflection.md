# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?

A commit history is useful because it records the changes made to a project, including what was changed and when the changes were committed. It helps developers identify the source of problems and return to an earlier working version if necessary. For example, if an issue occurs after modifying the repository documentation, I can check my commit history and compare commits such as `02fb131` (Add student name to README) and `1aec04a` (Update README in feature branch). This makes it easier to identify which change may have caused the issue and maintain the project systematically.

## Q2. Explain the difference between Git and GitHub, using your two repositories as examples.

Git is a distributed version control system that tracks changes to files and manages project history on a computer. GitHub is a web-based platform that hosts Git repositories online and supports collaboration between developers. In this practical activity, I used the `skills-introduction-to-github` repository to practise branches and pull requests through GitHub Skills. Meanwhile, I used the `scm-lab-evidence` repository to practise Git commands locally and push my project to GitHub.

## Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?

Working on a separate branch reduces the risk of introducing incomplete or incorrect changes directly into the main branch. A pull request allows other developers to review the proposed changes before they are merged. This helps identify errors, bugs, or conflicts earlier. As a result, the main branch remains more stable and reliable.

## Q4. State which of your commands changed only your computer and which changed GitHub.

Commands such as `git status`, `git add`, `git commit`, `git branch`, `git switch`, `git merge`, and `git restore` changed or managed the repository on my computer. The `git remote add` command configured the remote repository connection locally without changing GitHub. The `git push` command uploaded my local commits to GitHub, while `git pull` downloaded and integrated remote changes into my local repository. The `git clone` command created a local copy of a repository from GitHub without changing the original remote repository.

---

## Part 1: Git Concepts Table

| Concept | Definition |
|---|---|
| Repository | A project folder tracked by Git, including its version history. |
| Working Tree | The files and folders in the repository that are currently visible and can be edited. |
| Staging Area | An area where selected changes are prepared before being committed. |
| Commit | A saved snapshot of changes in the repository with a descriptive message. |
| Branch | A separate line of development that allows changes to be made independently. |
| Merge | The process of combining changes from one branch into another branch. |
| Remote | A version of a repository stored elsewhere, such as on GitHub. |
| Push | The process of uploading local commits to a remote repository. |
| Pull | The process of downloading and integrating changes from a remote repository into the local repository. |
| Clone | The process of creating a local copy of an existing remote repository. |

## Method

I used the Git command line through Git Bash to perform all repository operations, including initializing repositories, tracking changes, creating branches, committing changes, merging branches, cloning repositories, and synchronizing changes with GitHub.