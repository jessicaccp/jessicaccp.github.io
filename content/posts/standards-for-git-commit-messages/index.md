---
title: "Standards for Git commit messages"
slug: "standards-for-git-commit-messages"
# aliases: ""
date: 2023-07-26T11:31:38-03:00
showDateUpdated: true
draft: false
description: "Suggested practices for writing good Git commit messages"
summary: "Suggested practices for writing good Git commit messages"
categories:
- Programming
- Version control
tags:
- Git
# showTableOfContents: false
authors:
- "jessica-patricio"
---

Hi!

A commit message is part of the project's history. [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) gives a simple structure for them, and this post is my summary of it: the structure, the common types and the conventions that make a commit history easier to read.

There are variations of these rules, which change from team to team. I gathered the common parts and added examples, so I have a base I can use in my projects.

## Suggested structure

```text {title="Commit message structure" hl_lines=[3,5]}
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Some rules and conventions

- Keep the subject short. A common rule is about 50 characters for the subject and wrap the body at 72. Some guides use 80 or 100; choose one limit for the project.
- Write the description in the imperative, present tense: `fix`, not `fixed` or `fixes`.
- Angular and the Conventional Commits examples use a lowercase description without a final period. Other guides, like Tim Pope's, capitalize the subject. Pick one convention for the project.
- Leave a blank line between the description and the body, and between the body and the footer.
- Be objective and don't repeat what the diff already shows. The body is optional.

### Type

Conventional Commits gives special meaning to `fix` and `feat`; other types are allowed. The list below follows the Angular convention, which is widely used:

- `build`: Changes that affect the build system or external dependencies.
- `chore`: Changes that do not relate to a fix or feature and don't modify `src` or test files, e.g. updating dependencies.
- `ci`: Changes to continuous integration configuration files and scripts.
- `docs`: Documentation changes such as the README or other markdown files.
- `feat`: A new feature.
- `fix`: A bug fix.
- `perf`: A code change that improves performance.
- `refactor`: A code change that neither fixes a bug nor adds a feature.
- `revert`: Reverts a previous commit. A common format starts with `revert:` followed by the reverted commit's subject, with the reverted SHA in a footer, for example `Refs: 676104e`.
- `style`: Changes that don't affect the meaning of the code, e.g. whitespace, formatting, missing semicolons.
- `test`: Adding missing tests or correcting existing ones.

The type is lowercase and is followed by an optional scope in parentheses and a colon, for example `feat(parser):` or `fix:`. Feel free to use other types or to rename these, if it fits your project.

> [!IMPORTANT]
> Do not add a space before the colon.

### Scope

A noun describing a section of the codebase, in parentheses. Optional. For example, `fix(auth):` uses the scope `auth`.

### Description

A short summary of the code changes. Use the imperative, present tense, without a capitalized first letter and without punctuation at the end. Conventional Commits requires the description to follow the colon and space; the lowercase and no-period rules are common conventions.

### Body

Additional contextual information about the code changes, such as what changed and why. The diff already shows the implementation, so focus on the motivation and the original problem. It must begin with one blank line after the description and may consist of any number of newline-separated paragraphs. Some teams also write it in the imperative, present tense.

### Footer

The footer is optional and starts one blank line after the body, or after the description if there is no body. It is used for issue references and breaking change notes. A footer token uses a hyphen instead of spaces, for example `Reviewed-by: John Doe`. You can also close an issue with `Closes #123`.

### Breaking changes

A breaking change can be marked with `!` after the type or scope, for example `feat!: drop support for Node 18` or `feat(api)!: change the response format`. It can also be described in a `BREAKING CHANGE:` footer.

> [!NOTE]
> Conventional Commits treats `BREAKING CHANGE` as a footer token, not as a type.

## Examples

```text {title="feat"}
feat(parser): add support for multiline strings
```

```text {title="fix"}
fix(auth): reject expired tokens
```

```text {title="fix with body and footer"}
fix(api): handle empty pagination cursor

Return an empty page instead of a server error when the cursor is empty.

Closes #123
```

```text {title="breaking change"}
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

That's it. There is no single right set of rules, so pick the ones that fit your project and keep them consistent. I hope this gives you a base to start with.

Happy committing!

## References

- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- [Angular: Contributing to Angular - Commit Message Guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)
- [A Note About Git Commit Messages](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
- [How to Write Better Git Commit Messages – A Step-By-Step Guide](https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/)
- [How to Write Good Commit Messages: A Practical Git Guide](https://www.freecodecamp.org/news/writing-good-commit-messages-a-practical-guide/)
- [Git Commit Message Standard](https://gist.github.com/turbo/efb8d57c145e00dc38907f9526b60f17)
