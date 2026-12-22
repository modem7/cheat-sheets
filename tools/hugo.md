# Hugo
Static site generator: turns Markdown content and Go templates into a website, with a built-in preview server. Commands below were checked with Hugo 0.172.4.

Project: [Hugo](https://gohugo.io/)
Documentation: [Hugo documentation](https://gohugo.io/documentation/)

## Installation
COMMAND | DESCRIPTION
---|---
`brew install hugo` | macOS and Linux (Homebrew)
`winget install -e --id Hugo.Hugo` | Windows
`sudo snap install hugo` | Linux, includes Dart Sass; the project must be in your home directory or on removable media
`hugo version` | Installed version and build

- Distribution packages can lag well behind.
- Since 0.170.0 there is no `extended` edition: use the standard one, plus [Dart Sass](https://gohugo.io/functions/css/sass/#dart-sass) if you compile Sass. Before 0.170.0, LibSass and WebP encoding needed `extended`.
- Modules also need [Go](https://go.dev/doc/install) and Git.

## New Site and Content
COMMAND | DESCRIPTION
---|---
`hugo new project <PATH>` | New project skeleton (0.156.0+; `hugo new site` is an alias, and the only name before that)
`hugo new project <PATH> --format yaml` | Use `yaml` or `json` instead of `toml`
`hugo new theme <NAME>` | Theme skeleton in `themes/<NAME>`
`hugo new content posts/<NAME>.md` | New page from an archetype; path is relative to `content/`
`hugo new content posts/<NAME>/index.md` | New page as a leaf bundle
`hugo new content --kind <KIND> posts/<NAME>.md` | Use `archetypes/<KIND>.md`
`hugo new content --force posts/<NAME>.md` | Overwrite an existing file

A new project has no theme and no templates, so a build warns `found no layout file` until you add one. Create a theme, then set `theme = '<NAME>'` in `hugo.toml`:

```bash
hugo new project my-site
cd my-site
git init
hugo new theme my-theme
echo "theme = 'my-theme'" >> hugo.toml
hugo new content posts/first-post.md
hugo server --buildDrafts
```

Put the `theme` line above any `[table]` in an existing `hugo.toml`.

Archetype lookup for `posts/x.md`: `archetypes/posts.md`, then `archetypes/default.md`; the project wins over the theme at each step.

## Server
Serves on <http://localhost:1313/> with live reload, in the `development` environment.

COMMAND | DESCRIPTION
---|---
`hugo server` | Build, serve and watch
`hugo server -D` | Include drafts
`hugo server -p <PORT>` | Change the port
`hugo server --bind 0.0.0.0 --baseURL http://<HOST_IP>:1313/` | Reach it from other machines (default bind is `127.0.0.1`)
`hugo server --navigateToChanged` | Browser jumps to the page you edited
`hugo server --disableFastRender` | Full rebuild on each change
`hugo server --renderToMemory` | Do not write to disk
`hugo server --openBrowser` | Open the site on start
`hugo server --poll 700ms` | Poll for changes (NFS, SMB, WSL on a Windows drive)
`hugo server -e production` | Preview with production configuration

## Build
`hugo` and `hugo build` are the same: output goes to `public/`, environment `production`.

COMMAND | DESCRIPTION
---|---
`hugo build` | Build the site
`hugo build --minify` | Minify HTML, XML and other output
`hugo build --gc` | Remove unused cache files afterwards (not stale files in `public/`)
`hugo build --cleanDestinationDir` | Remove stale files from the destination; deletes files
`hugo build -b <URL>` | Override `baseURL` (`--baseURL`)
`hugo build -d <DIR>` | Output directory (`--destination`)
`hugo build -s <DIR>` | Project directory (`--source`)
`hugo build -e <ENV>` | Build environment (`--environment`)
`hugo build -D` | Include drafts (`--buildDrafts`)
`hugo build -F` | Include future-dated pages (`--buildFuture`)
`hugo build -E` | Include expired pages (`--buildExpired`)
`hugo build --cacheDir <DIR>` | Cache location
`hugo build --panicOnWarning` | Stop on the first warning
`hugo list drafts` | CSV of drafts; also `all`, `future`, `expired`, `published`

A plain build does not empty `public/`: pages that are now drafts or deleted stay there from earlier builds.

## Directory Layout
PATH | PURPOSE
---|---
`hugo.toml` | Project configuration
`config/` | Optional split configuration, by environment
`archetypes/` | Templates for new content
`assets/` | Files processed by Hugo Pipes (Sass, JS, images)
`content/` | Pages and page resources
`data/` | JSON, TOML, YAML or XML read by templates
`i18n/` | Translation tables
`layouts/` | Templates
`static/` | Copied to `public/` unchanged
`themes/` | Themes
`public/` | Build output; do not commit
`resources/` | Cached asset pipeline output

- A project file overrides the theme file at the same path.
- `_index.md` makes a branch bundle (a list page such as a section, which can have child pages).
- `index.md` makes a leaf bundle (a single page with its resources); content files below it do not become pages.

## Front Matter
Metadata at the top of a content file: TOML between `+++`, YAML between `---`, or JSON.

```toml
+++
title = 'My Post'
date = '2026-01-15T09:00:00Z'
draft = false
tags = ['homelab']
weight = 10
[params]
  author = 'AUTHOR_NAME'
+++
```

FIELD | EFFECT
---|---
`title` / `linkTitle` | Page title and shorter link text
`date` / `lastmod` | Created and modified dates
`draft` | Not built without `-D`
`publishDate` | Not built before this date without `-F`
`expiryDate` | Not built after this date without `-E`
`weight` | Order within a list
`slug` | Replace the last part of the URL
`url` | Replace the whole URL path
`aliases` | Old paths that redirect here
`description` / `summary` | Meta description and teaser text
`type` / `layout` | Choose a different template
`params` | Your own values (`.Params.author` in templates)

Dates without an offset use `timeZone` from the configuration, or UTC.

## Configuration
Hugo reads `hugo.toml`, `hugo.yaml` or `hugo.json` (in that order of precedence) from the project root.

```toml
baseURL = 'https://example.com/'
locale = 'en-GB'
title = 'My Site'
theme = 'my-theme'
timeZone = 'Europe/London'
enableRobotsTXT = true

[params]
  description = 'Notes and how-tos'

[[menus.main]]
  name = 'Posts'
  pageRef = '/posts'
  weight = 10

[markup.goldmark.renderer]
  unsafe = true # allow raw HTML in Markdown
```

`locale` replaced `languageCode` in 0.158.0.

For per-environment settings, use a directory. `_default` loads first, then the environment's folder overrides it:

```text
config/
├── _default/
│   ├── hugo.toml
│   └── params.toml
└── production/
    └── params.toml
```

COMMAND | DESCRIPTION
---|---
`hugo config` | Effective configuration, including defaults (keys in lower case)
`hugo config -e <ENV>` | Configuration for one environment
`hugo config mounts` | Configured file mounts
`hugo build --config a.toml,b.toml` | Merge files; later ones win
`HUGO_BASEURL=https://example.com/ hugo build` | Override a setting from the environment
`HUGO_PARAMS_DESCRIPTION=TEXT hugo build` | Override a value under `params`

Precedence, lowest first: default, configuration files, `HUGO_` environment variables, command-line flags. Before 0.170.0, environment variables such as `HUGO_BUILDDRAFTS` could override flags.

## Modules
Hugo Modules use Go modules to pull in themes and other components.

```bash
hugo mod init github.com/<USER>/<REPO>
```

```toml
[[module.imports]]
  path = 'github.com/gohugo-ananke/ananke/v2' # example theme; needs Dart Sass
  # version = 'v2.24.0' # optional pin (0.150.0+); `hugo mod get` then ignores this import
```

COMMAND | DESCRIPTION
---|---
`hugo mod get` | Download imports and record them in `go.mod` and `go.sum`
`hugo mod get -u` | Update all modules
`hugo mod get -u ./...` | Update all modules recursively
`hugo mod get <MODULE>@<VERSION>` | Move to a specific version
`hugo mod graph` | Dependency graph
`hugo mod tidy` | Remove unused entries from `go.mod` and `go.sum`
`hugo mod vendor` | Copy modules into `_vendor/`, which builds then use
`hugo mod verify` | Check cached modules have not changed
`hugo mod npm pack` | Combine the modules' npm dependencies, then run `npm install`
`hugo mod clean` | Delete this project's module cache
`hugo mod clean --all` | Delete the module cache for all projects

Commit `go.mod` and `go.sum`. For local theme work, add `replace <MODULE> => <LOCAL_PATH>` to `go.mod`.

## Deploy to GitHub Pages
Set **Settings > Pages > Build and deployment > Source** to **GitHub Actions**, then add `.github/workflows/hugo.yaml`:

```yaml
name: Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: pages
  cancel-in-progress: false

env:
  HUGO_VERSION: 0.172.4

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          submodules: recursive
          fetch-depth: 0 # full history for .GitInfo and lastmod

      - id: pages
        uses: actions/configure-pages@v6

      - name: Install Hugo
        run: |
          set -euo pipefail
          tarball="hugo_${HUGO_VERSION}_linux-amd64.tar.gz"
          base="https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}"
          curl -fsSL -o "${RUNNER_TEMP}/${tarball}" "${base}/${tarball}"
          curl -fsSL -o "${RUNNER_TEMP}/checksums.txt" "${base}/hugo_${HUGO_VERSION}_checksums.txt"
          (cd "${RUNNER_TEMP}" && grep " ${tarball}\$" checksums.txt | sha256sum -c -)
          mkdir -p "${RUNNER_TEMP}/hugo-bin"
          tar -xzf "${RUNNER_TEMP}/${tarball}" -C "${RUNNER_TEMP}/hugo-bin" hugo
          echo "${RUNNER_TEMP}/hugo-bin" >> "${GITHUB_PATH}"

      - name: Build
        run: hugo build --gc --minify --baseURL "${{ steps.pages.outputs.base_url }}/"

      - uses: actions/upload-pages-artifact@v5
        with:
          path: public

  deploy:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v5
```

Add Go, Node.js or Dart Sass setup steps if the site uses modules, npm packages or Sass. See [Deploy to GitHub Pages](https://gohugo.io/host-and-deploy/deploy-to-github-pages/) and [GitHub Actions](../cicd/github-actions.md).

## Troubleshooting
COMMAND | DESCRIPTION
---|---
`hugo build --logLevel debug` | Verbose build log (`error`, `warn`, `info`, `debug`)
`hugo build --printPathWarnings` | Pages publishing to the same path
`hugo build --printUnusedTemplates` | Templates that are never used
`hugo build --templateMetrics --templateMetricsHints` | Find slow templates
`hugo build --ignoreCache` | Ignore the file caches
`hugo env` | Version details for bug reports

In a template, `{{ debug.Dump .Params }}` prints a value.

SYMPTOM | FIX
---|---
`found no layout file for "html"` | No template for that page kind: add a theme or templates in `layouts/`
Page or home page missing | Check `draft`, `date`, `publishDate` and `expiryDate`; try `-D -F -E`
Child pages of a section missing | Rename the section's `index.md` to `_index.md`
`target path conflicts with existing content` | The file already exists; use another name or `--force`
Deleted or draft pages still in `public/` | `hugo build --cleanDestinationDir`
CSS and links broken on GitHub Pages | `baseURL` must include the repository path for a project site
`languageCode was deprecated` | Rename it to `locale`
`Dart Sass not found` | Install Dart Sass, in CI too
`transpiler` set to `libsass` errors (0.170.0+) | Remove the option or set `dartsass`
`module declares its path as: X but was required as: Y` | The module has moved or been renamed: import path `X`
Changes not picked up by the server | `hugo server --poll 700ms` or `--disableFastRender`
Symlinked content ignored | Use a [module mount](https://gohugo.io/configuration/module/#mounts-1) instead

## See Also
- [GitHub Actions](../cicd/github-actions.md)
- [Markdown](../misc/markdown.md)
- [Go and Rust Toolchains](go-rust-toolchains.md)
