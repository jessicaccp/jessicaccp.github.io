---
title: "Creating a GitHub page using Hugo"
slug: "creating-a-github-page-using-hugo"
# aliases: ""
date: 2023-06-26T22:27:56-03:00
showDateUpdated: true
draft: false
description: "A step-by-step guide to publishing a personal GitHub page and managing the content with Hugo"
summary: "A step-by-step guide to publishing a personal GitHub page and managing the content with Hugo"
categories:
- Tutorial
tags:
- GitHub Pages
- Hugo
# showTableOfContents: false
authors:
- "jessica-patricio"
---

Hello!

GitHub Pages lets you host a personal website directly from a repository, and Hugo generates the pages from Markdown. This post shows how I set up my own page, from the first repository to the published site.

This is my first post here, so welcome. :)

## Before you start

You'll need a [GitHub](https://github.com/) account.

> [!IMPORTANT]
> The repository must be public for GitHub Pages on free plans.

## Create the repository

Create a repository named `your-username.github.io`. Choose a license and create a README file, like any other project.

Open a shell prompt, go to the directory where you keep your repositories and clone it:

```bash
$ cd path/to/my-repositories
$ git clone git@github.com:your-username/your-username.github.io.git
```

If you don't have an SSH key configured, use the HTTPS URL instead:

```bash
$ git clone https://github.com/your-username/your-username.github.io.git
```

## Configure GitHub Pages

Go to the repository page on GitHub, open **Settings**, then **Pages**. Under **Build and deployment**, choose **Deploy from a branch**. Select the branch you use (`main` or `master`) and the `/docs` folder, then click **Save**.

Now every file in `docs/` will be published. It will be the root of your website.

## Install Hugo

Choose the best way to install Hugo for your operating system on the [Hugo installation page](https://gohugo.io/installation/). Mine is *MX Linux*, which uses Debian packages, so I installed it with:

```bash
$ sudo apt install hugo
```

The version in your package manager may be older than the latest release. To check the installation, run:

```bash
$ hugo version
```

The output will look similar to this, with the version and platform of your installation:

```text {title="hugo version"}
hugo v0.173.2-7d9b685ae3e1024172ea3ad0aea8fc197643b5e6 linux/amd64 BuildDate=2026-12-27T14:59:10Z VendorInfo=gohugoio
```

## Create the site

Go to the repository you cloned and create a Hugo site in it:

```bash
$ cd path/to/my-repositories/your-username.github.io
$ hugo new site . --force
```

The `--force` flag is needed because the directory already contains the README and other files.

Create some test content:

```bash
$ hugo new content/test-page/index.md
$ hugo new content/posts/test-post/index.md
```

## Run the local server

Write something in the `.md` files you just created and change the settings as you wish. Then run:

```bash
$ hugo server -D
```

Open `http://localhost:1313` in your browser. The `-D` flag shows pages marked as `draft: true`. These pages will not be available when you generate your HTML content.

## Configure the site

Before pushing, locate `config.toml` or `hugo.toml`. In this file, set at least:

```toml {title="hugo.toml"}
baseURL = "https://your-username.github.io/"
publishDir = "docs"
```

> [!IMPORTANT]
> The `baseURL` must match the final URL of your site.

The `publishDir` tells Hugo to generate the site in `docs/`.

Create an empty `.nojekyll` file in the `static` directory so GitHub Pages serves the Hugo output without processing it with Jekyll:

```bash
$ touch static/.nojekyll
```

Hugo copies the file to `docs/.nojekyll` when it builds the site.

## Publish

The publishing flow is:

```mermaid
flowchart LR
  A["Markdown content"] --> B["hugo build"]
  B --> C["docs/"]
  C -->|git push| D["GitHub repository"]
  D --> E["GitHub Pages"]
```

Write a new post, set the file to `draft: false` and save. Every time you run `hugo` in the site directory, the HTML is generated under `docs/` from the content you created and didn't mark as draft:

```bash
$ hugo
$ git add .
$ git commit -m "Publish initial Hugo site"
$ git push
```

Wait a little. Soon your GitHub page will be live at `https://your-username.github.io`.

That's it. To update the site, edit the content, run `hugo`, commit the changes and push again.

Create a portfolio, a blog, whatever you want.

Happy building!

## References

- [Hugo documentation](https://gohugo.io/getting-started/)
- [Hugo installation](https://gohugo.io/installation/)
- [GitHub Pages documentation](https://docs.github.com/en/pages)
