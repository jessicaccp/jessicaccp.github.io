---
title: "More Git commands"
slug: "more-git-commands"
# aliases: ""
date: 2027-01-01T01:30:00-03:00
draft: false
description: "More Git commands for conflicts, rebase and history recovery."
summary: "More Git commands for conflicts, rebase and history recovery."
categories:
- Programming
- Version control
tags:
- Git
- Shell
series:
- "Git commands"
series_order: 2
# showTableOfContents: false
authors:
- "jessica-patricio"
---

Hey!

In [Basic Git commands](/posts/basic-git-commands/) I covered the everyday commands for checking changes, staging, committing, branching, stashing and syncing. This second part goes further into merge conflicts, rebase, cherry-pick, reflog, tags and bisect.

These commands are useful when the history gets more complicated or when you need to find and undo a change.

## Resolving merge conflicts

A merge conflict happens when two branches change the same lines, or when one branch deletes a file that the other modified. Git stops the merge and asks you to decide.

Run `git status` to see the conflicted files. Open one of them and you will find markers like this:

```text {title="Conflict markers"}
<<<<<<< HEAD
content from the current branch
=======
content from the branch being merged
>>>>>>> branch-name
```

Edit the file, keep the content you want and remove the markers. Then stage the resolved file and finish the merge:

```bash
$ git add file-name
$ git commit
```

Git opens the editor with a merge commit message. Save and close it. If you want to cancel the merge, run:

```bash
$ git merge --abort
```

The flow looks like this:

```mermaid
flowchart TD
  A["git merge branch-name"] --> B{"Conflict?"}
  B -->|No| C["Merge commit created"]
  B -->|Yes| D["Edit the conflicted files"]
  D --> E["git add file-name"]
  E --> F["git commit"]
  D --> G["git merge --abort"]
```

## Rebasing

Rebase moves a branch's commits on top of another branch. It creates a linear history, but it rewrites the commits.

```text {title="Rebase"}
before:
A---B---C  main
     \
      D---E  feature

after:
A---B---C  main
          \
           D'---E'  feature
```

To rebase the current branch onto `main`:

```bash
$ git switch feature
$ git rebase main
```

If a conflict appears, resolve it, stage the file and continue:

```bash
$ git add file-name
$ git rebase --continue
```

To cancel the rebase:

```bash
$ git rebase --abort
```

Interactive rebase lets you edit the last commits:

```bash
$ git rebase -i HEAD~3
```

The editor lists the last three commits. You can `pick`, `reword`, `squash` or `drop` them.

> [!WARNING]
> Avoid rebasing commits that have already been pushed to a shared branch.

| Command | History | When to use |
| --- | --- | --- |
| `git merge` | Keeps the branch and creates a merge commit | Shared branches |
| `git rebase` | Moves the commits and creates a linear history | Local branches before merging |

## Cherry-picking

Cherry-pick applies a single commit from another branch to the current branch. Find the commit hash with `git log --oneline` and run:

```bash
$ git cherry-pick commit-hash
```

If there is a conflict, resolve it, stage the file and continue:

```bash
$ git add file-name
$ git cherry-pick --continue
```

To cancel:

```bash
$ git cherry-pick --abort
```

The diagram below shows a commit from `feature` being applied to `main`:

```text {title="Cherry-pick"}
A---B---C  main
     \
      D---E  feature

git cherry-pick E
```

## Reflog

Reflog records where `HEAD` and branches have been. It is useful to recover commits after a reset, a rebase or a deleted branch. Run:

```bash
$ git reflog
```

The output lists the recent positions of `HEAD`:

```text {title="Reflog output"}
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
e4f5g6h HEAD@{1}: commit: Add new feature
```

To recover a commit, create a branch at the commit hash:

```bash
$ git switch -c recovered e4f5g6h
```

> [!WARNING]
> The reflog is local and temporary. It is not a backup.

## Tags

Tags mark specific commits, usually releases.

```bash
$ git tag
$ git tag v1.0.0
$ git tag -a v1.0.0 -m "Release 1.0.0"
$ git push origin v1.0.0
```

1. Lists the tags.
2. Creates a lightweight tag.
3. Creates an annotated tag with a message.
4. Pushes the tag to the remote.

To push all tags, run:

```bash
$ git push --tags
```

To delete a tag locally and remotely, run:

```bash
$ git tag -d v1.0.0
$ git push origin --delete v1.0.0
```

## Bisect

Bisect finds the commit that introduced a bug by checking out commits in the middle of a range. Start by marking the current commit as bad and a known good commit:

```bash
$ git bisect start
$ git bisect bad
$ git bisect good v1.0.0
```

Git checks out a commit in the middle. Test it and mark it as good or bad:

```bash
$ git bisect good
$ git bisect bad
```

Repeat until Git identifies the first bad commit. Finish with:

```bash
$ git bisect reset
```

You can automate the test with `git bisect run`.

That's it. These commands help when the history gets more complicated: conflicts, rebase, cherry-pick, reflog, tags and bisect.

Happy committing!

## References

- [Git documentation](https://git-scm.com/docs)
- [Pro Git Book](https://git-scm.com/book/en/v2)
- [GitHub Docs: Resolving a merge conflict using the command line](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line)
