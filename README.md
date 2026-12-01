# Rendir SSG — GitHub Action

Build a static site from a directory of Markdown files using [Rendir](https://gitlab.com/hahihula/rendir) (GitHub mirror: [Hahihula/rendir](https://github.com/Hahihula/rendir)).

The action runs the prebuilt `hahihula/rendir` Docker image, so there is no Rust toolchain to install and builds finish in seconds. The built site ships its own Vue and scripts (`assets/rendir/`) — nothing is loaded from a CDN at view time.

## Usage

```yaml
- uses: actions/checkout@v4
- uses: Hahihula/rendir-action@v0.2.0
  with:
    input: content      # required — your content directory
    output: dist        # optional, default: dist
    template: blog      # optional: blog | slideshow | mdbook | path/to/your/theme
```

Requires a Linux runner with Docker (`ubuntu-latest` works).

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `input` | yes | — | Content directory (Markdown + optional `rendir.toml`), relative to the repository root |
| `output` | no | `dist` | Directory the generated site is written to |
| `template` | no | `blog` | Built-in template (`blog`, `slideshow`, `mdbook`) or the path of a theme folder in the repository |
| `version` | no | the matching rendir release | Rendir version = image tag: `0.2.0`, `0.2`, or `latest` |
| `image` | no | `hahihula/rendir` | Docker image to run (without tag), e.g. a mirror |
| `offline` | no | `false` | `true` ships the Vue build embedded in rendir instead of downloading the newest matching one at build time |
| `args` | no | — | Extra arguments for `rendir build`, space-separated |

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
      - uses: Hahihula/rendir-action@v0.2.0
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

Action versions follow rendir versions: `@v0.2.0` runs rendir 0.2.0 — the same scheme as rendir's GitLab CI/CD component (`gitlab.com/hahihula/rendir/build@v0.2.0`). Pin the action version for reproducible builds; set the `version` input to run another rendir release with the same action.

Each rendir release adds a matching tag here (bump `version`'s default in `action.yml`, then tag `vX.Y.Z`). Rendir images on Docker Hub are tagged `X.Y.Z`, `X.Y` and `latest`.

## GitLab?

Use rendir's CI/CD component:

```yaml
include:
  - component: $CI_SERVER_FQDN/hahihula/rendir/build@v0.2.0
    inputs:
      job_name: pages
      template: blog
```

## License

MIT, same as Rendir itself.
