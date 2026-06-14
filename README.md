# Rendir SSG — GitHub Action

Build a static site from a directory of Markdown files using [Rendir](https://gitlab.com/hahihula/rendir) (GitHub mirror: [Hahihula/rendir](https://github.com/Hahihula/rendir)).

The action runs the prebuilt `hahihula/rendir-alpine` Docker image (< 8 MB), so there is no Rust toolchain to install and builds finish in seconds.

## Usage

```yaml
- uses: actions/checkout@v4
- uses: Hahihula/rendir-action@v1
  with:
    input: content      # required — your content directory
    output: dist        # optional, default: dist
    template: blog      # optional, default: blog (blog | slideshow | mdbook)
    version: latest     # optional — rendir version (image tag), default: latest
```

Requires a Linux runner with Docker (`ubuntu-latest` works).

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `input` | yes | — | Path to the content directory, relative to the repository root |
| `output` | no | `dist` | Directory the generated site is written to |
| `template` | no | `blog` | Template to use: `blog`, `slideshow`, or `mdbook` |
| `version` | no | `latest` | Rendir version to use — any image tag: a version (e.g. `0.3.0`), a commit hash, or `latest` |
| `image` | no | `hahihula/rendir-alpine` | Docker image to run (without tag); switch to `hahihula/rendir` for the standard image |

## Deploying to GitHub Pages

```yaml
name: Deploy site to GitHub Pages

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

One-time setup in your site repository: **Settings → Pages → Source: GitHub Actions**.

## Versioning

The action and rendir itself are fully decoupled: the rendir version is just the `version` input, defaulting to `latest`. Rendir's Docker images are tagged by version, commit hash, and `:latest` on every release, so any historical build is reachable without touching this action. Action releases (`v1`, `v1.x.y`) therefore only happen when the action's own interface or behavior changes — pin `version` to an exact rendir release for fully reproducible builds.

## License

MIT, same as Rendir itself.
