---
name: git
description: Use whenever committing, reviewing history, or pushing. Sets small-commit discipline, author identity, and the optional push to a private remote.
---

# Git

## Commits

- One logical change per commit.
- Clear message: what changed and why, in one line. Add a short body only if needed.
- Include the `ROADMAP.md` update in the same commit as the work.
- Review `git status` and `git diff --staged` before committing.
- Never commit secrets, keys, `.env` files, or generated junk. Use `.gitignore`.
- Use the author identity configured for the repo. Do not change it.

## Optional private remote

- If a private remote is configured (`git remote -v` shows one), push after each commit:
  ```
  git push
  ```
- If no remote is configured, stay local-only. Do not create a remote unless asked.
- Never force-push unless the human explicitly asks.

## History

- Do not rewrite published history.
- Use `git log --oneline` to see recent work before starting.

## Local first

- Commit in the local repo on the human's machine. Servers are deploy targets, never working copies.
