---
title: "Using virtualenv in Python"
slug: "using-virtualenv-in-python"
# aliases: ""
date: 2023-07-03T14:18:30-03:00
showDateUpdated: true
draft: false
description: "Creating and managing a virtual environment in Python"
summary: "Creating and managing a virtual environment in Python"
categories:
- Tutorial
- Programming
tags:
- Python
- Pip
- Virtualenv
- Shell
# showTableOfContents: false
authors:
- "jessica-patricio"
---

## About virtualenv

Hi!

Installing Python packages globally can cause compatibility problems between projects. A virtual environment isolates a project's dependencies, so they don't interfere with each other.

Virtualenv is a tool for creating these environments. It has its own installation directories and doesn't share libraries with other virtual environments.

Python 3.3+ also includes [venv](https://docs.python.org/3/library/venv.html), which covers the basic use case. On Debian or Ubuntu, you may need `sudo apt install python3-venv` to use it. If you only need a simple environment, `python3 -m venv venv` is enough. This post uses `virtualenv`, a third-party alternative.

The workflow in this post is:

```mermaid
flowchart LR
  A["Install virtualenv"] --> B["Create venv"]
  B --> C["Activate venv"]
  C --> D["Install packages"]
  D --> E["Freeze requirements"]
  C --> F["Deactivate"]
```

## Installation

On Debian or Ubuntu, install `pip` first:

```bash
$ sudo apt install python3-pip
$ python3 -m pip install --upgrade pip
$ python3 -m pip install virtualenv
```

Prefer to use `python3 -m pip` instead of just `pip`, as the Python documentation suggests.

You may see a warning like this (the path and versions depend on your system):

```text {title="pip warning"}
WARNING: The scripts pip, pip3 and pip3.10 are installed in '/home/your-user/.local/bin' which is not on PATH. Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
```

If you're using Bash on Linux, add that directory to your PATH in `~/.bashrc` and reload the file:

```bash
$ echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
$ source ~/.bashrc
```

After reloading the shell, the warning should be gone.

## Setting the environment

Go to your project's directory. We'll create the virtual environment and call it `venv`.

```bash
$ python3 -m virtualenv venv
```

Your venv is set and there should be a folder inside your project named `venv`. Whenever you want to activate the environment, use the activate script:

```bash
$ source venv/bin/activate
```

It'll show something like `(venv)` next to your user on the shell prompt. On Windows, the activation script is `venv\Scripts\activate`.

> [!TIP]
> If you're using Git, add the environment folder to `.gitignore`:

```bash
$ echo 'venv' >> .gitignore
```

As you install packages, you can record their exact versions in a requirements file:

```bash
$ python3 -m pip freeze > requirements.txt
```

On another machine, create and activate a virtual environment and install the requirements with:

```bash
$ python3 -m pip install -r requirements.txt
```

To leave the environment, run:

```bash
$ deactivate
```

## Installing packages

You can have a look at [PyPI](https://pypi.org/search/) and explore the packages you can use in your project without worrying about every package installed on your system.

With the environment activated, install a package with the command below. You can also install a specific version:

```bash
$ python3 -m pip install package_name
$ python3 -m pip install package_name==0.3
```

> [!WARNING]
> Do not use `--user` inside a virtual environment. The active environment already isolates the packages; `--user` would install outside it.

After installing a package, update the requirements file again.

That's it. Activate the environment before installing dependencies, and keep `requirements.txt` updated so the project can be recreated elsewhere.

Happy coding!

## References

- [Virtualenv](https://virtualenv.pypa.io/en/latest/)
- [venv documentation](https://docs.python.org/3/library/venv.html)
- [Python Packaging User Guide](https://packaging.python.org/en/latest/tutorials/installing-packages/)
- [pip documentation](https://pip.pypa.io/en/latest/user_guide/)
