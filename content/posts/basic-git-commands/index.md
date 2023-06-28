---
title: "Basic Git Commands"
slug: "basic-git-commands"
aliases: ""
date: 2023-06-28T14:34:30-03:00
draft: true
description: "Some Git commands and what they do"
summary: "Some Git commands and what they do"
categories:
- Tips
- Programming
tags:
- Git
# keywords:
# - 
showTableOfContents: true
---

Hey! How are you today?

I was studying some specificies of GitHub and it came to me that I should really know the basics before going into something harder. So I'm writing this post to help me to remember the purpose of these Git commands.

## Initial Git settings

```bash
$ git config --global user.name "Your Name"
$ git config --global user.email "youraddress@mail.com"
```

1. Sets the name for the author of the commits transactions.
2. Sets the e-mail for the author of the commits transactions.

## Starting a project

```bash
$ git init
$ git clone https://github.com/github-username/repository-name.git
$ git clone git@github.com:github-username/repository-name.git
```

1. Starts a git repository on a existing directory.
2. Downloads an existing repository from GitHub using HTTPS. You'll have to enter your GitHub password.
3. Same as 2, but using SSH. You'll have to previously register an SSH Key on your GitHub settings.

## Setting branches

```bash
$ git branch branch-name
$ git branch -d branch-name
$ git checkout branch-name
```

1. Creates a new branch.
2. Deletes the branch.
3. Switches to the branch.

## Making changes

```bash
$ git add file-name
$ git add .
$ git add file1 file2 file3
$ git commit -m "Description of the changes made"
```

1. Adds the changes made on the file to the commit you're creating.
2. Same as 1, but adds all the modified files of the directory (recursively) that weren't added before.
3. Same as 1, but with multiple files.
4. Adds a descriptive message for the modification of the files you added to the commit.

## Synching local and remote files

```bash
git pull
git push
```

1. Updates the local repository with the new commits from the remote repository.
2. Uploads the commits from local to remote repository.

References:
[Git Cheat Sheets](https://training.github.com/)