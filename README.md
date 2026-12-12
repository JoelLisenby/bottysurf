# bottysurf

A minimalist method for working with AI coding agents. One capable agent, git, and a few tightly related skills. Nothing to install.

Bodysurfing is surfing with no board. Just fins and the wave. Bottysurf treats bot work the same way: strip the gear down to what moves you forward.

## What it is

A handful of plain Markdown files you copy into a repo or paste into your AI app:

- `AGENTS.md`: the rules the agent follows.
- `ROADMAP.md`: a short, living record of where the project is going and where it stands.
- `agents/`: three agent profiles (coder, reviewer, writer).
- `skills/`: four skills (roadmap upkeep, git discipline, rsync deploys, code style).

No dependencies. No installer. No framework. Copy the files and go.

## How you talk to it

You talk to the agents through your AI provider's own app, such as Grok Bot or any provider chat app that supports agents and skills. There is no custom harness or CLI wrapper to maintain. Paste each `agents/*.md` into the app's agent profile or description, and load each `skills/*/SKILL.md` into the app's skills feature.

## The method

1. **The agent keeps the roadmap.** `ROADMAP.md` holds the destination, current state, next steps, and open questions. The agent updates it in the same commit as the work, so it never drifts from the code.
2. **Don't block on questions.** The agent stops only for destructive, costly, or irreversible choices. Otherwise it picks the simplest option, logs the assumption under "Open questions" in `ROADMAP.md`, and keeps going. Real questions are batched at the end of the run.
3. **Small commits.** Clear messages, one logical change each. Optionally, push to a private remote after each commit if one is configured. Local-only otherwise.
4. **Simple deploys.** rsync over SSH to Linux servers. Dry run first, directories 755, files 644. Secrets are never committed or printed.
5. **Local first.** The agent works in the repo on your own machine, and you watch commits and diffs land in your editor. The server only ever receives deploys.
6. **Minimal code.** Smallest correct solution. Question every dependency. Delete dead code. Readable over clever.

## File layout

```
bottysurf/
  README.md
  AGENTS.md
  ROADMAP.md
  LICENSE
  TUTORIAL.md
  agents/
    coder.md
    reviewer.md
    writer.md
  skills/
    roadmap/SKILL.md
    git/SKILL.md
    deploy-rsync/SKILL.md
    code-style/SKILL.md
  examples/
    static-site/
    balloon-pop/
```

## Quick start

1. Copy `AGENTS.md` and `ROADMAP.md` into the root of your project repo.
2. Paste the agent profiles you want from `agents/` into your AI app's agent profiles, and add the skills from `skills/` to its skills feature.
3. Ask your bot to fill in `ROADMAP.md`: tell it the destination in a sentence or two, and it writes the roadmap and commits it. Read it and fix anything off.
4. Tell the agent what to build. Review its commits and the "Open questions" section of `ROADMAP.md` when it reports back.

For a full walkthrough of one session, read [TUTORIAL.md](TUTORIAL.md). The end state is in [examples/static-site/](examples/static-site/). For three agents working together in a group, see [examples/balloon-pop/](examples/balloon-pop/).

## Local first

The agent works in the repo on your own machine. Nothing touches a server until you deploy.

- Open the repo in VS Code. Watch commits land in the **Source Control** panel, inspect diffs there, and view history with a Git Graph-style view or `git log`.
- When the work is ready, deploy to staging or production with rsync over SSH. See `skills/deploy-rsync/SKILL.md`.
- If you want to edit files yourself, let the agent finish its run first so you are not both writing at once.

## Optional: backups with Syncthing

Syncthing is separate from the workflow. If you want, use it to sync your local project folders to a backup server or another destination. Add `.stfolder`, `.stversions`, and `~syncthing~*.tmp` to `.gitignore` so Syncthing files are never committed.

## Why not persona and ceremony frameworks

Some agent frameworks rebuild an agile team out of personas: analyst, product manager, architect, scrum master, developer, QA. They pass handoff documents between them, such as PRDs, architecture docs, and chunked stories, and they ship an installer and configuration files. That process exists to make up for weak context. A capable agent with git, a short roadmap in the repo, and a few focused skills already has the context. The ceremony mostly spends tokens and creates more documents to keep in sync. If a long build needs a written spec, a concise roadmap committed alongside the code covers it with nothing to install.

## License

MIT. See [LICENSE](LICENSE).
