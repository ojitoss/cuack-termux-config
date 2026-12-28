# cuack-termux-config

My personal Termux setup and dotfiles: package installation, Vim configuration, symlinks, and small scripts for generating blog Markdown (table of contents and prev/next navigation footer).

## Requirements

- [Termux](https://termux.dev/) on Android (`pkg` package manager)
- Git

## Setup

Clone the repository into `~/.dotfiles` and run `init.sh` from your home directory:

```sh
cd ~
git clone https://github.com/ojitoss/cuack-termux-config.git .dotfiles
cd ~
./.dotfiles/init.sh
```

> **Note:** `init.sh` sets `git config --global user.name` and `user.email` to my personal identity. If you fork or use this repo, update those values in `init.sh` first.

### What `init.sh` does

1. **`dep/install.sh`** — installs packages with `pkg i`:
   - `rust`, `nodejs`, `deno`, `vim`, `eza`
2. **Git identity** — sets global `user.name` and `user.email`.
3. **`dep/links.sh`** — creates symlinks:
   - `~/.vimrc` → `~/.dotfiles/vimrc`
   - `~/.blogs-script` → `~/.dotfiles/blogs-script`
   - `~/.agents/skills/git-commit-workflow` → `~/.dotfiles/skills/git-commit-workflow`

## Repository layout

| Path | Description |
| --- | --- |
| `init.sh` | Entry point that runs installation, git config, and symlinks |
| `dep/install.sh` | Installs Termux packages |
| `dep/links.sh` | Links config files and global agent skills into `$HOME` |
| `vimrc` | Vim config (line numbers, 2-space indentation, `desert` colorscheme, `coc.nvim` via vim-plug) |
| `blogs-script/` | Helper scripts for blog posts in Markdown |
| `skills/` | Personal global agent skills, symlinked into `~/.agents/skills/` |

### Vim notes

`vimrc` uses [vim-plug](https://github.com/junegunn/vim-plug) and [coc.nvim](https://github.com/neoclide/coc.nvim). After running `init.sh`, install vim-plug and run `:PlugInstall` inside Vim to get completions working.

## Blog scripts (`blogs-script/`)

These scripts work with numbered blog folders (`1.md`, `2.md`, ... plus a `README.md` index).

- **`getter.sh <blog_index>`** — prints the max index, blog slug, and section titles for the blog at `<blog_index>` (configured in the `blogs_names` / `blogs_sections` arrays inside the script).
- **`table-of-contents.sh <blog_index>`** — prints a `## Table of contents` list linking to `<n>.md` files.

  ```sh
  ~/.blogs-script/table-of-contents.sh 0
  ```

- **`footer.sh <blog_index> <post_number>`** — prints a Markdown navigation table (`Prev | Table of contents | Next`) for a 0-based `<post_number>`, using `None` at the ends.

  ```sh
  ~/.blogs-script/footer.sh 0 0
  ```
