---
draft: false
title: "Basic Git commands"
slug: "basic-git-commands"
# aliases: ""
date: 2023-06-28T14:34:30-03:00
showDateUpdated: true
description: "Some Git commands that every developer should know about"
summary: "Some Git commands that every developer should know about"
categories:
- Programming
- Version control
tags:
- Git
- Shell
series:
- "Git commands"
series_order: 1
# showTableOfContents: false
authors:
- "jessica-patricio"
---

Hey!

Git is part of the daily workflow of most developers. A few commands cover the most common operations, and this post is a quick reference for the ones I use most.

I wrote it while I was studying Git, so I could remember the purpose of each command. There is a lot more in the Git documentation, but these commands are a good base.

The flow between the areas Git works with is:

```mermaid
flowchart LR
  W["Working tree"] -->|git add| S["Staging area"]
  S -->|git commit| L["Local repository"]
  L -->|git push| R["Remote repository"]
  R -->|git fetch| L
  R -->|git pull| W
```

## Initial Git settings

```bash
$ git config --global user.name "Your Name"
$ git config --global user.email "youraddress@mail.com"
$ git config --list
```

1. Sets the name used for commits.
2. Sets the email used for commits.
3. Shows the current Git configuration.

## Starting a project

```bash
$ git init
$ git clone https://github.com/github-username/repository-name.git
$ git clone git@github.com:github-username/repository-name.git
$ git remote add origin https://github.com/github-username/repository-name.git
```

1. Starts a Git repository in an existing directory.
2. Downloads an existing repository from GitHub using HTTPS. You'll authenticate with a personal access token or a credential manager.
3. Same as 2, but using SSH. You need to add an SSH key to your GitHub account first.
4. Connects a local repository to a remote one. Use this after `git init` when the remote repository already exists on GitHub.

## Setting branches

```bash
$ git branch
$ git branch -a
$ git branch branch-name
$ git switch branch-name
$ git switch -c branch-name
$ git merge branch-name
$ git branch -d branch-name
```

1. Lists the local branches.
2. Lists all branches, including remote-tracking branches.
3. Creates a new branch.
4. Switches to the branch.
5. Creates a new branch and switches to it.
6. Merges the branch into the current branch. This [article](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) explains it better.
7. Deletes the branch. Use `-D` to force deletion if it isn't merged.

Modern Git uses `git switch` for branches and `git restore` for files. `git checkout` still works for both.

## Checking changes

```bash
$ git status
$ git diff
$ git diff --staged
$ git log --oneline
```

1. Shows the state of the working tree and the staging area.
2. Shows the changes that are not staged.
3. Shows the changes that are staged.
4. Shows the recent commits in a compact format.

## Making changes

```bash
$ git add file-name
$ git add .
$ git add file1 file2 file3
$ git rm file-name
$ git commit -m "Description of the changes made"
```

1. Stages the changes to the file for the next commit.
2. Stages all changes in the current directory and its subdirectories.
3. Stages the changes to multiple files.
4. Removes the file from the working tree and stages the removal.
5. Records the staged changes in a new commit with a message.

## Undoing changes

```bash
$ git restore file-name
$ git restore --staged file-name
$ git commit --amend -m "Description of the changes made"
$ git revert commit-hash
```

1. Discards the changes in the working tree.
2. Removes the file from the staging area, keeping the changes in the working tree.
3. Updates the last commit with the staged changes and a new message.
4. Creates a new commit that reverts a previous commit. Use this for commits that have already been pushed.

> [!CAUTION]
> `git restore` discards changes in the working tree. Use it with care.

> [!WARNING]
> Avoid amending commits that have already been pushed.

## Basics of stashing

```bash
$ git stash push -m "Description of the changes made"
$ git stash list
$ git stash pop
$ git stash apply
```

1. Saves the uncommitted changes into a stack with a description, so you can return to them later.
2. Lists the stashes.
3. Applies the latest stash and removes it from the stack.
4. Applies the latest stash and keeps it on the stack.

## Syncing local and remote repositories

```bash
$ git remote -v
$ git fetch
$ git pull
$ git push
$ git push -u origin main
```

1. Shows the configured remotes.
2. Downloads new commits from the remote without merging them into the current branch.
3. Downloads and merges the remote changes into the current branch.
4. Uploads the local commits to the remote repository.
5. Pushes the current branch to `origin` and sets the upstream branch. Use it on the first push.

That's it. These commands cover the everyday workflow: check what changed, stage, commit, branch, stash and sync. There is a lot more in the Git documentation, but this is a good base to start with.

Happy committing!

## References

- [Git Cheat Sheets](https://training.github.com/)
- [Git Reference](https://git-scm.com/docs)
- [Pro Git Book](https://git-scm.com/book/en/v2)
