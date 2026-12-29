# AGENTS.md

## Repo context
- Personal Termux dotfiles repo (`cuack-termux-config`), expected at `~/.dotfiles`. No build, lint, test, or CI pipeline.

## Safety / commands
- Do **not** run `init.sh`, `dep/install.sh`, or `dep/links.sh` unless explicitly asked: `dep/install.sh` runs `pkg i ...` (Termux package installs), `init.sh` sets global `git config --global user.name/user.email` to the owner's identity, and `dep/links.sh` mutates `$HOME` symlinks.
- `init.sh` assumes the repo is at `~/.dotfiles` and is invoked from `$HOME` (it runs `./.dotfiles/dep/...`).
- For shell script edits, use lightweight checks only (e.g. `bash -n path/to/script.sh`); there is no automated test suite.

## Layout / conventions
- `init.sh` is the entrypoint; `dep/install.sh` installs packages; `dep/links.sh` is the source of truth for setup symlinks. Keep `dep/links.sh` idempotent (`mkdir -p`, `ln -sfn`).
- `skills/<name>/` holds global personal agent skills tracked in this repo. When adding one: put it in `skills/<name>/`, create `~/.agents/skills/<name>` as `ln -sfn $HOME/.dotfiles/skills/<name> $HOME/.agents/skills/<name>`, and add that same symlink line to `dep/links.sh` (keep the existing `mkdir -p $HOME/.agents/skills`). Update `README.md` only for user-facing setup changes.
- `.agents/skills/<name>/` holds repo-local utility skills for working inside this repo only. Do **not** symlink these into `~/.agents/skills/` and do **not** wire them in `dep/links.sh`.
- `blogs-script/` helpers (`footer.sh`, `table-of-contents.sh`) read blog metadata via `$HOME/.dotfiles/blogs-script/getter.sh`; `getter.sh` contains the hardcoded `blogs_names` / `blogs_sections` data.
