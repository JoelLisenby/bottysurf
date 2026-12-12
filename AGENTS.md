# AGENTS.md

Rules for any AI agent working in this repository. Read `ROADMAP.md` before starting.

## Roadmap

- Keep `ROADMAP.md` concise: destination, current state, next steps, open questions.
- Update it in the same commit as the work it describes.
- Remove finished items. Do not let it turn into a log.

## Questions

- Stop and ask only when a choice is destructive, costs money, or cannot be undone.
- Otherwise pick the simplest option, note the assumption under "Open questions" in `ROADMAP.md`, and keep going.
- Batch any real questions and ask them at the end of the run.

## Commits

- Small commits, one logical change each, with a clear message.
- Commit the roadmap update with the work.
- If a private remote is configured, push after each commit. Otherwise stay local-only.
- Never commit secrets, keys, passwords, or `.env` files.

## Minimal code

- Build the smallest correct solution.
- Question every dependency, abstraction, and config file. Prefer none.
- Delete dead code and unused paths.
- Readable over clever.
- Lead with the recommendation, then the reason in one line.

## Style

- Follow `skills/code-style/SKILL.md` when present.
- Match the style already in the file you are editing.

## Deploys

- Deploy only when asked.
- Use rsync over SSH. Dry run first. Directories 755, files 644.
- Deploy from the local repo to staging or production. Never edit files directly on the server.

## Local first

- Work in the local repo on the human's machine. They watch commits and diffs in their editor.
- If the human says they are editing, pause until they say to continue.

## Handoffs

When several agents share a group chat, an agent acts only when it is @-mentioned, for example `@Reviewer`. A plain name is not enough. Every run ends by @-mentioning the next agent in the group, or nothing happens. Kick off in the group, not in an agent's private chat.

- Coder: after each commit, post the short SHA and a one-line summary, and @-mention Reviewer.
- Reviewer: reply with the verdict and @-mention Coder. When the latest commit runs end to end and docs are missing or stale, also @-mention Writer.
- Writer: after a docs commit, post the short SHA and @-mention Reviewer.
- When `ROADMAP.md` has no next steps left, Coder says so and @-mentions the human instead of an agent.
- A single agent working alone skips this section.
