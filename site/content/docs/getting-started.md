---
title: Getting Started
order: 1
chapter: "01"
summary: Install the single native binary, build from source, enable shell completions, and launch your first Rubric site.
next_path: /docs/cli/
next_title: CLI Reference
---

## Installation

Install the latest prebuilt binary (adds `~/.rubric/bin` to your `PATH` and enables completions for `zsh`, `bash`, or `fish`):

```sh
curl -fsSL https://raw.githubusercontent.com/xchrisbailey/rubric/main/install.sh | sh
```

If installing from a private repository, pass `GITHUB_TOKEN` (or `GH_TOKEN`). Supported environment variables and flags:

| Variable / Flag | Default | Description |
| --- | --- | --- |
| `RUBRIC_VERSION` / `--version` | `latest` | Pin a specific release tag (e.g. `v0.3.0`) |
| `RUBRIC_HOME` | `~/.rubric` | Base install directory (completions stored under `$RUBRIC_HOME/completions`) |
| `RUBRIC_INSTALL_DIR` / `--dir` | `$RUBRIC_HOME/bin` | Binary install directory |
| `RUBRIC_SHELL` / `--shell` | `$SHELL` | Override detected shell (`zsh`, `bash`, `fish`, `sh`) |
| `RUBRIC_NO_MODIFY_PATH` / `--no-modify-path` | `0` | Skip editing shell rc files for `PATH` |
| `RUBRIC_NO_COMPLETIONS` / `--no-completions` | `0` | Skip installing shell completions |
| `GITHUB_TOKEN` / `GH_TOKEN` | — | Auth token for private GitHub Releases |

## Building from Source

Requires the Blood toolchain (`blood`). From the repository root:

```sh
blood build --release --opt 3 --lto full -o rubric
```

Place `./rubric` somewhere on your `PATH` (for example `/usr/local/bin/rubric`).

## Shell Completions

Rubric generates completions for `bash`, `zsh`, and `fish`:

```sh
# zsh
rubric completions zsh > "${fpath[1]}/_rubric"

# bash
rubric completions bash > /etc/bash_completion.d/rubric

# fish
rubric completions fish > ~/.config/fish/completions/rubric.fish
```

## Quick Start

```sh
# Scaffold a new blog site and initialize git
rubric init my-site --template blog --git
cd my-site

# Start the live-reload dev server and open it in your browser
rubric dev --open

# Create a draft post (add --bundle for posts/hello-world/index.md, --edit to open in $VISUAL/$EDITOR)
rubric new posts/hello-world --tags "blood,ssg"

# Flip draft: false and set date to today (UTC)
rubric publish posts/hello-world --bump-date

# Build with minification and strict link checking
rubric build --minify --strict --stats

# Preview the production output locally (default port 4173)
rubric preview --open
```

## Project Layout

A Rubric project is anchored by `rubric.toml`. When `--root` / `-r` is omitted, Rubric searches upward from the current working directory to find `rubric.toml`, so CLI commands work from any subdirectory.

```text
my-site/
├── rubric.toml         # Site and build configuration
├── content/            # Markdown (.md) and template (.hbs) pages and page bundles
├── layouts/            # Outer HTML shell (html.hbs) and section/single/list layouts
├── partials/           # Reusable template snippets included via {{#partial src="..."}}
├── archetypes/         # Frontmatter/content templates used by `rubric new`
├── data/               # JSON/TOML/YAML data exposed globally as $data
├── assets/             # Processed CSS, JS, images, and inline assets
├── static/             # Copied verbatim into the output directory
├── public/             # Generated site output (configurable via build.out_dir)
└── .rubric/            # Incremental build cache and external link check cache
```

> [!TIP]
> Ready to ship? Run `rubric build --minify --strict --stats` followed by `rubric check --external --strict` to catch broken internal links, missing heading fragments, and dead external URLs before deploying.
