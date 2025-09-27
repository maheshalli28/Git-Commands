# Git-Commands

# Git Commands Reference

This README contains a list of common Git commands along with explanations to help you manage your Git repositories effectively.

---

## Table of Contents

- [Git Configuration](#git-configuration)
- [Repository Setup](#repository-setup)
- [Branching](#branching)
- [Remote Repositories](#remote-repositories)
- [Staging and Committing](#staging-and-committing)
- [Pushing and Pulling](#pushing-and-pulling)
- [Cloning](#cloning)
- [Removing Remote](#removing-remote)

---

## Git Configuration

| Command                                   | Description                                      |
|-------------------------------------------|------------------------------------------------|
| `git config --global user.name "Name"`   | Set your global Git username.                   |
| `git config --global user.email "email"` | Set your global Git email.                       |
| `git config --list`                       | List all Git configurations.                     |

---

## Repository Setup

| Command                 | Description                               |
|-------------------------|-------------------------------------------|
| `git init`              | Initialize a new Git repository locally. |
| `git status`            | Check the status of files in the repo.   |

---

## Branching

| Command                         | Description                                                   |
|---------------------------------|---------------------------------------------------------------|
| `git branch`                    | List all local branches.                                      |
| `git branch <branch-name>`      | Create a new branch (does not switch to it).                 |
| `git checkout <branch-name>`    | Switch to an existing branch.                                |
| `git checkout -b <branch-name>`| Create a new branch and switch to it immediately.           |
| `git merge <branch-name>`       | Merge specified branch into the current branch.              |

---

## Remote Repositories

| Command                                        | Description                                                   |
|------------------------------------------------|---------------------------------------------------------------|
| `git remote -v`                                | List remote repositories and their URLs.                      |
| `git remote add <name> <url>`                   | Add a new remote repository with the given name and URL.     |
| `git remote remove <name>`                      | Remove a remote repository by name.                           |
| `git push -u <remote> <branch>`                 | Push branch to remote and set upstream tracking.             |
| `git fetch <remote>`                            | Fetch changes from remote without merging.                    |
| `git pull <remote> <branch>`                    | Fetch and merge changes from remote branch.                   |

---

## Staging and Committing

| Command                       | Description                                        |
|-------------------------------|----------------------------------------------------|
| `git add <file>`              | Stage a specific file for commit.                 |
| `git add .`                   | Stage all changes in the current directory.       |
| `git commit -m "message"`    | Commit staged changes with a message.             |
| `git log`                    | View commit history.                               |
| `git diff`                   | See changes not staged yet.                        |

---

## Pushing and Pulling

| Command                         | Description                                           |
|---------------------------------|-------------------------------------------------------|
| `git push`                     | Push committed changes to the remote repository.     |
| `git push -u origin <branch>`  | Push a new branch and set upstream tracking.         |
| `git pull`                     | Fetch and merge changes from remote.                  |

---

## Cloning

| Command                                                   | Description                                           |
|-----------------------------------------------------------|-------------------------------------------------------|
| `git clone <repo-url>`                                    | Clone entire repository locally.                      |
| `git clone --branch <branch> --single-branch <repo-url>`  | Clone only the specified branch from the repo.        |
 `git clone https://<User-name>@<repo-url>`                 | Clone private  repository locally.                    |


---

## Removing Remote

| Command                         | Description                                      |
|---------------------------------|------------------------------------------------|
| `git remote remove <remote-name>` | Remove a remote repository from your local Git. |


---

## Additional Tips

- Use **SSH keys** or **Personal Access Tokens (PATs)** for secure authentication.
- Always check your current branch with `git branch` before committing.
- Use meaningful commit messages for better project history.

