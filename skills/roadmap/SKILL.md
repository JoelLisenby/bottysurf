---
name: roadmap
description: Use when starting work in a repo, finishing a task, making an assumption, or when the project's destination or next steps change. Keeps ROADMAP.md concise and in sync with the code.
---

# Roadmap

`ROADMAP.md` is the project's memory. It tells any agent or human where the project is going and where it stands.

## Sections

- **Destination**: one or two sentences on what done looks like.
- **Current state**: what works now, a few lines.
- **Next steps**: a short checklist, in order.
- **Open questions**: assumptions made without asking, for the human to review.

## Rules

1. Read `ROADMAP.md` before starting work.
2. Update it in the same commit as the work.
3. Check off or remove finished steps. Update current state.
4. When you decide without asking, add one line under "Open questions" stating the assumption.
5. When the human answers an open question, apply it and remove the line.
6. Keep it short. It is a roadmap, not a changelog. Git history holds the details.
7. Never put secrets in it.
