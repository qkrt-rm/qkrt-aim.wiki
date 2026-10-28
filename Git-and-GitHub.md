These notes are created through “A Practical Guide to Git and GitHub for Windows Users: From Beginner to Expert in Easy Step-By-Step Exercises” by Roberto Vormittag.

# Definitions

## What is Git?

Git is a Version Control System (VCS). It allows for tracking and managing changes to software code. Git stores the history of changes in a database called a repository (a folder containing your project files, plus a special .git subdirectory created by Git to store project history information). 

## What is GitHub?

GitHub is a hosting service for Git repositories on the Internet. Also, a social networking site for developers to follow each other’s activities.

# Hosting Your Projects on GitHub

## Cloning a repository from GitHub

The GitHub repository of your project is called the central repository. Developers never work on the central repository, they clone it instead and work independently on their local copy, adding files and making changes. Only when the changes have been thoroughly tested the central repo is updated.

```bash
$ git clone https://github.com/your-name/your-repo.git
```

The project on your laptop is called the working directory or the working tree.

## Workflow

Developers usually go about their work in the local repository using the following routine:

1. Add or make changes to the source code in the working directory. 
2. Test that the changes work as expected. 
3. Run `git status` to see what has changed (Added files are called untracked files).
4. Stage the changes you want to commit as a unit with the `git add <file_name or folder_name>` command.
5. Run the `git commit -m "<Commit comment>"` command to record the changes in the repository.
6. To update the GitHub repository with the new version of the project, run the `git push origin main` command. 

# Project Version Control with Git

### Why two phases for committing?

The reason why Git uses two phases - staging and committing - to update the repository is that by staging first you can group all related changes into a single commit and give it a meaningful comment.

## Viewing Project History

You can check the history of commits in a project by running the `git log` command.

A commit is a central concept in Git. Each commit represents a version of your project. You can also think of a commit as a snapshot of your project at a specific point in time. Commits allow users to undo changes in a project and go back to previous versions. 

## Comparing Versions

There are several versions of a file in a Git project:

1. The working directory version (the one that you use for editing).
2. The staged version (after you run `git add <file>` to add the file to the index for the next commit)
3. The committed versions (one version for each commit)

## Undoing Changes

There are three possible undo scenarios in Git:

1. Undoing changes in the working directory before staging
2. Undoing changes after staging and before committing 
3. Undoing committed changes

### Undoing Changes Before Staging

All you have to do is to revert the file back to its last committed version using the `git checkout <file>` command.

### Undoing Changes After Staging

Run `git restore —staged <file>` to un-stage the change. Then run `git checkout` to restore the last committed version.

### Undoing Committed Changes

Run the git revert command specifying the hash of the unwanted commit as shown in your git log output.

- e.g. `git revert c0a71ac`

## Tagging Versions

You can use Git to attach a tag to easily identify a stable version of a project with the git tag command. The tag can be any arbitrary string but traditional versioning schemes assign a number sequence starting with zero. Run `git tag -a v0.1 <hash> -m “v0.1”` to add a tag to a commit. You can now refer to this commit version using the assigned tag instead of the hash.

# Working with Branches

A branch represents an independent line of development in a project with its own separate history of commits. In large projects each new feature or bug fix is often developed on a separate branch, and, once completed, merged into the main code base.

- The `git branch <name>` command creates a new branch with a specified name. You can list the branches in the local repository by running the `git branch` command.
- The `git checkout <branch>` command switches to the specified branch making it the current branch.

When you run the `git checkout <branch>` command the HEAD pointer moves to the last commit of the branch you are checking out, and the content of the working directory reflects what is pointed to by HEAD. 

<img width="851" height="424" alt="image" src="https://github.com/user-attachments/assets/176e0a9f-77c0-4497-b3a2-19a5eb9a773f" />

It's good practice to switch branches only when the working directory is clean.

## Merging

In a typical Git workflow, developers normally implement a feature request on a separate branch. This way they can freely experiment with changes without affecting the main code base. The changes are thoroughly tested in the feature branch. Only after successful testing, the changes are merged into the main development branch. 

- The `git merge` command lets you integrate separate timelines of development into a single branch. For example, to merge the feature-1 branch into the main branch, run `git merge feature-1` while in the main branch.
