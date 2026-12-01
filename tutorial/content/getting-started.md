---
title: Deploying with Rendir SSG (GitHub Action)
author: Hahihula
date: 2024-01-01
tags: [rendir, github-actions, static-site, markdown]
---

# Deploying with Rendir SSG (GitHub Action)

The Rendir GitHub Action builds a static site from a directory of Markdown files and makes the output available for deployment — in roughly the time it takes to pull a small Docker image. No Rust toolchain, no npm install, no configuration ceremonies.

## How it works

The action runs the [Rendir](https://github.com/Hahihula/rendir) static site generator inside the prebuilt `hahihula/rendir` Docker image (Alpine-based, small). You point it at a content directory, choose a template, and it writes a complete site to an output directory, ready for `upload-pages-artifact` or any other deployment step.

```
your Markdown files → Rendir → static site (HTML + JS)
                                     ↓
                            GitHub Pages / any host
```

The built site carries everything it needs — Vue and rendir's scripts are written into `assets/rendir/`, nothing is loaded from a CDN at view time — so it keeps working for years without maintenance.

## Quickstart

Add this step to an existing workflow — after `actions/checkout`:

```yaml
- uses: Hahihula/rendir-action@v0.2.0
  with:
    input: content      # your Markdown directory
    output: dist        # where the site lands
    template: blog      # blog | slideshow | mdbook | path/to/your/theme
```

That's it. The generated site is in `dist/` and ready for the next step.

## Full example: deploy to GitHub Pages

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: Hahihula/rendir-action@v0.2.0
        with:
          input: content
          output: dist
          template: blog

      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

**One-time setup in your repository:** go to **Settings → Pages** and set the source to **GitHub Actions**.

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `input` | yes | — | Content directory (Markdown + optional `rendir.toml`), relative to the repository root |
| `output` | no | `dist` | Directory the generated site is written to |
| `template` | no | `blog` | Built-in template (`blog`, `slideshow`, `mdbook`) or the path of a theme folder in your repository |
| `version` | no | the matching rendir release | Rendir image tag: `0.2.0`, `0.2`, or `latest` |
| `image` | no | `hahihula/rendir` | Docker image without tag (override for a mirror) |
| `offline` | no | `false` | `true` ships the Vue build embedded in rendir instead of downloading the newest matching one |
| `args` | no | — | Extra arguments for `rendir build` |

## Versions

Action versions follow rendir versions: `Hahihula/rendir-action@v0.2.0` runs rendir 0.2.0. Pin the action version and your builds are reproducible; upgrading rendir is a one-line change. To run a different rendir with the same action, set `version`:

```yaml
- uses: Hahihula/rendir-action@v0.2.0
  with:
    input: content
    version: "0.2"     # newest 0.2.x image
```

Rendir images on Docker Hub are tagged `X.Y.Z`, `X.Y` and `latest` on every release.

## Templates and themes

Rendir ships three built-in templates. Choose one with the `template` input:

**`blog`** — Home page with post cards, tag filtering, and full-text search. `index.md` is the home page; every Markdown file with a `date` is listed as a post.

**`slideshow`** — Presentation slides with keyboard and touch navigation. Each slide is a `<Slide>` component in your Markdown.

**`mdbook`** — Book or documentation layout with a sidebar, previous/next navigation, and full-text search. Works with the same directory structure as [mdBook](https://rust-lang.github.io/mdBook/).

Or point `template` at your own theme: a folder of layouts (`index.html`, `post.html`, …) plus an optional `assets/` folder. See the [Rendir README](https://gitlab.com/hahihula/rendir) for themes, layouts and `[[ … ]]` placeholders.

## Frontmatter and site config

Add metadata to any Markdown file with a YAML frontmatter block — all of it reaches the templates, typed, as `meta`:

```markdown
---
title: My First Post
author: Jane Smith
date: 2024-06-01
tags: [rust, web, tools]
---

Content starts here.
```

Site-wide settings go in `rendir.toml` in the content directory:

```toml
[site]
title = "My site"
description = "What it is about"
base_url = "https://you.github.io/your-repo/"   # makes the RSS feed links absolute
```

## Requirements

- A Linux runner with Docker. `ubuntu-latest` works.
- The content directory (and a custom theme, if any) must be inside the repository — the action mounts `GITHUB_WORKSPACE` into the container.

## Links

- [Rendir repository](https://gitlab.com/hahihula/rendir) (canonical, GitLab)
- [Rendir mirror](https://github.com/Hahihula/rendir) (GitHub)
- [Docker Hub — hahihula/rendir](https://hub.docker.com/r/hahihula/rendir)
