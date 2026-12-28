---
name: dotfiles-skill-creator
description: Create or update global personal agent skills in this dotfiles repo. Use when working inside ~/.dotfiles and the user wants a new skill added to skills/, wants an existing ~/.agents skill moved into this repo, or wants the skill wired via dep/links.sh and symlinked into ~/.agents/skills. Also use when the user says "create a skill for my dotfiles" or asks to turn a workflow into a global skill stored in this repo. Follows the skill-creator process for drafting and refining, but applies this repo's layout and linking conventions.
---

# Dotfiles Skill Creator

Create personal global agent skills for this Termux dotfiles repo. This is a repo-local wrapper around the `skill-creator` workflow: use `skill-creator` to interview, draft, test, and refine the skill's content, but store and wire the result using this repo's conventions.

## Scope

- **This skill is repo-local** (`.agents/skills/dotfiles-skill-creator/`). Do not symlink it into `~/.agents/skills/` and do not add it to `dep/links.sh`.
- **Skills created by this workflow are global personal skills**. They live in `skills/<skill-name>/` in this repo and are symlinked into `~/.agents/skills/`.

## Repo conventions

- Repo root: `/data/data/com.termux/files/home/.dotfiles`
- Global skills directory in repo: `skills/<skill-name>/`
- Global discovery path: `~/.agents/skills/<skill-name>` (symlink to the repo copy)
- Setup wiring: `dep/links.sh` (run by `init.sh`)

## Workflow

1. **Load `skill-creator`** and follow its process to understand intent, draft the skill, and (when useful) test/improve it. Keep the real instructions in the skill being created.
2. **Create the skill in this repo** at `skills/<skill-name>/`.
   - Use the real skill name as the folder name.
   - `SKILL.md` is required, with YAML frontmatter (`name`, `description` at minimum).
   - Add `scripts/`, `references/`, `assets/`, or `evals/` only when they earn their keep.
3. **Wire the global symlink** so the skill is active now and after future setups:
   - Ensure the target exists: `mkdir -p $HOME/.agents/skills`
   - Create/update the symlink: `ln -sfn $HOME/.dotfiles/skills/<skill-name> $HOME/.agents/skills/<skill-name>`
   - Add the same `ln -sfn ...` line to `dep/links.sh` (keep the existing `mkdir -p $HOME/.agents/skills` line; do not duplicate it).
4. **If the skill already exists globally as a real folder**, move it into `skills/<skill-name>/` first, then replace the original location with the symlink. Preserve unrelated symlinks/folders in `~/.agents/skills/`.
5. **Update docs when appropriate**. If the new skill is a user-facing part of this dotfiles setup, update `README.md` (the `skills/` row and/or symlink list) to mention it. Skip README changes for experimental/internal skills unless the user asks.
6. **Verify**:
   - `ls -la $HOME/.agents/skills/<skill-name>` points to `$HOME/.dotfiles/skills/<skill-name>`
   - The skill's `SKILL.md` is readable through the symlink
7. **Commit** by following the `git-commit-workflow` skill: propose the message, wait for approval, then commit only what the user approved. Do not push unless explicitly asked.

## Notes

- Do not copy third-party installed skills into this repo unless the user asked to vendor them; this workflow is for personal/custom skills.
- Keep `dep/links.sh` idempotent (`ln -sfn`, `mkdir -p`).
- When editing `dep/links.sh`, match the existing simple shell style.
