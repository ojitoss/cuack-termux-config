---
name: git-commit-workflow
description: How the agent should use git when finishing tasks — propose a Conventional Commits message for approval before committing, never commit or push on its own except for single-file AGENTS.md/README.md doc changes which it commits and pushes immediately without asking, and write the body as the reason or design decision rather than a longer description of the change. Use this whenever a task in a git repository is done, or when the user asks to commit, push, write a commit message, or mentions conventional commits, even if they don't name this skill.
---

# Git commit workflow

Git history is a record the user reads later, so commits are normally only created with their approval. Finishing a task usually means stopping at a proposed message, not creating a commit.

## 1. Finish the work, then stop

Do not run `git commit` or `git push` at the end of a task, even if the task was entirely about making edits. Check `git status` and `git diff` to see what actually changed, then present the proposal in section 2 and wait for the user's reply.

Pushing is a separate decision. Approving a commit never implies pushing; only push when the user explicitly asks to push.

The one exception is section 2a: a change to exactly one of `AGENTS.md` or `README.md` is committed and pushed immediately without asking, as explicitly authorized by the user. That authorization does not extend to any other change.

## 2. Propose the message

Show this structure:

```
Title: <type(scope): short description of the change itself>
Body: <why the change was made — the reason or design decision>
```

The `Title:` and `Body:` labels are only for the user to review. They are not part of the committed message.

- Always propose a `Title:`.
- Propose a `Body:` whenever there is a genuine reason or design decision behind the change. If there is none, don't pad it — say there's no body worth recording, so the user can still choose "only title".
- If the change set is exactly one of `AGENTS.md` or `README.md`, use the strict format and immediate commit/push flow in section 2a instead of the general rules below.

## 2a. Strict format and immediate commit/push for single-file `AGENTS.md` / `README.md` changes

When the change touches **exactly one** of `AGENTS.md` or `README.md` and nothing else, this section overrides sections 1, 2, and 4:

1. Check `git status` and `git diff` to confirm the only changed file is that one file, with no secrets or unrelated work swept in.
2. Build the message:
   - **Title:** `docs: update <file>` when the file already exists, or `docs: add <file>` when this change creates it. Use the literal filename (`AGENTS.md` or `README.md`), with no scope and no extra subject text.
   - **Body:** always include the reason or design decision when updating an existing file. Omit the body entirely when adding a new file.
3. Stage only that file and commit without asking: `git commit -m "<title>"` for an add, or `git commit -m "<title>" -m "<body>"` for an update. Keep `Title:` / `Body:` labels out of the actual commit message.
4. Immediately run `git push` for the current branch (no force push, no branch switching), then report the short hash, subject, and push result. If the push fails, report the error instead of forcing it.

Examples:

```
Title: docs: update AGENTS.md
Body: AGENTS.md is loaded into every agent session, so recording the docs-only commit format there keeps future proposals consistent.
```

```
Title: docs: add README.md
```

If both files change together, or any other file is part of the change set, follow the normal propose-and-wait flow in sections 1–2. Every other commit still requires approval and is never pushed automatically.

## 3. Write the title for *what*

Use Conventional Commits: `type(scope): msg`, with a short imperative subject describing the change itself, not why it was made.

- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `perf`, `chore`, `build`, `ci`, `style`, `revert`.
- `scope` is optional and names the affected area, e.g. `feat(login): ...`.
- Use `!` before the colon for breaking changes, e.g. `feat(api)!: require auth tokens`.
- Keep it to one short line; no rationale, no file list, no expanded technical detail.

## 4. Write the body for *why*

The body explains the motivation or design decision behind the change — why this approach was chosen, what problem it solves, or what trade-off was accepted.

It is not a longer description of the change. Don't restate the title, turn the diff into a changelog, or list the files touched. If the title already says everything that needs saying, leave the body out.

**Examples**

```
Title: feat(login): persist sessions on the server
Body: Local-only state loses the user's session on reinstall, so keeping it server-side
makes sign-in survive device changes.
```

```
Title: fix(cart): clamp quantity to available stock
Body: Overselling was possible when two tabs checked out the same last item;
clamping at write time avoids a race without locking the whole cart.
```

## 5. Turn the user's reply into the commit

The user's reply both chooses the message and approves the commit.

| User says | Command |
| --- | --- |
| "only title", "just the title", "title only", "no body" | `git commit -m "<title>"` |
| "both", "with body", "add both", "include the body" | `git commit -m "<title>" -m "<body>"` |
| A general approval like "yes" or "go ahead" | Use the proposal as shown (with body if one was proposed) |

Two `-m` flags make git put the first string in the subject and the second in the body, separated by a blank line. Never include `Title:` or `Body:` in the actual message. If the reply doesn't approve committing, do nothing and wait.

## 6. Git hygiene around the commit

- Inspect `git status` and `git diff` before staging; stage only the files belonging to this change. Avoid blanket `git add -A` / `git add .` when unrelated, generated, or sensitive files are present.
- Never commit secrets, credentials, or build artifacts. If any are present, stop and tell the user.
- Don't amend, rebase, reset, rewrite history, force push, or discard uncommitted work without an explicit request. Ask before switching branches or stashing if there are uncommitted changes.
- After committing, report the short hash and subject so the user can verify what was created.
- Only push when explicitly asked, and push the current branch unless told otherwise.
