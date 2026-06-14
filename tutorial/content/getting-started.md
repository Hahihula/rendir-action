---
title: Deploying with Rendir SSG (GitHub Action)
author: Hahihula
date: 2024-01-01
tags: [rendir, github-actions, static-site, markdown]
---

# Deploying with Rendir SSG (GitHub Action)

The Rendir GitHub Action builds a static site from a directory of Markdown files and makes the output available for deployment — in roughly the time it takes to pull a small Docker image. No Rust toolchain, no npm install, no configuration ceremonies.

## How it works

The action runs the [Rendir](https://github.com/Hahihula/rendir) static site generator inside the prebuilt `hahihula/rendir-alpine` Docker image (under 8 MB). You point it at a content directory, choose a template, and it writes a complete site to an output directory, ready for `upload-pages-artifact` or any other deployment step.

```
your Markdown files → Rendir → static site (HTML + JS)
                                     ↓
                            GitHub Pages / any host
```

## Quickstart

Add these two steps to an existing workflow — after `actions/checkout`:

```yaml
- uses: Hahihula/rendir-action@v1
  with:
    input: content      # your Markdown directory
    output: dist        # where the site lands
    template: blog      # blog | slideshow | mdbook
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

      - uses: Hahihula/rendir-action@v1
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
| `input` | yes | — | Path to the content directory, relative to the repository root |
| `output` | no | `dist` | Directory the generated site is written to |
| `template` | no | `blog` | Template: `blog`, `slideshow`, or `mdbook` |
| `version` | no | `latest` | Rendir image tag to use — pin a version (e.g. `0.3.0`) for reproducible builds |
| `image` | no | `hahihula/rendir-alpine` | Docker image name without tag; use `hahihula/rendir` for the standard image |

## Pinning a Rendir version

By default the action uses the `:latest` image tag, which always points to the most recent Rendir release. For fully reproducible builds, pin the `version` input to a specific release:

```yaml
- uses: Hahihula/rendir-action@v1
  with:
    input: content
    template: blog
    version: 0.3.0     # pin to an exact Rendir release
```

Rendir images are tagged with the version number, the commit hash, and `:latest` on every release, so any historical version is always available.

The action version (`@v1`) and the Rendir version are fully independent — a new Rendir release never requires a new action release.

## Templates

Rendir ships three built-in templates. Choose one with the `template` input:

**`blog`** — Blog landing page with post cards, tag filtering, and full-text search. Organise content in a flat directory of Markdown files with YAML frontmatter.

**`slideshow`** — Presentation slides with keyboard and touch navigation. Each slide is a `<Slide>` component in your Markdown.

**`mdbook`** — Book or documentation layout with a sidebar, previous/next navigation, and full-text search. Works with the same directory structure as [mdBook](https://rust-lang.github.io/mdBook/).

## Frontmatter

Add metadata to any Markdown file with a YAML frontmatter block:

```markdown
---
title: My First Post
author: Jane Smith
date: 2024-06-01
tags: [rust, web, tools]
---

Content starts here.
```

The `blog` and `mdbook` templates use `title`, `date`, `author`, and `tags` to build the index and navigation automatically.

## Requirements

- A Linux runner with Docker. `ubuntu-latest` works.
- The content directory must be inside the repository (the action mounts `GITHUB_WORKSPACE` into the container).

## Links

- [Rendir repository](https://gitlab.com/hahihula/rendir) (canonical, GitLab)
- [Rendir mirror](https://github.com/Hahihula/rendir) (GitHub)
- [Docker Hub — hahihula/rendir-alpine](https://hub.docker.com/r/hahihula/rendir-alpine)
- [Docker Hub — hahihula/rendir](https://hub.docker.com/r/hahihula/rendir)
