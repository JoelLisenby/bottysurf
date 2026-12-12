# Example: balloon-pop with three agents in a group

This demo runs the method with all three agent profiles at once. A Coder, a Reviewer, and a Writer share one group chat and one local repo. The human posts the destination once and watches the commits.

## The project

A browser game. Balloons drift by and players pop them. Each pop is animated to match how a real balloon bursts. It works single player and multiplayer. Points go up until you hit 100, then you can play again.

## Setup

1. Create a new local repo and copy in `AGENTS.md`, `ROADMAP.md`, and `skills/` from bottysurf. Commit that as the first commit.
2. In your AI app, create three agents. Paste `agents/coder.md`, `agents/reviewer.md`, and `agents/writer.md` into their profiles.
3. Add a short project note to the top of each profile: the repo path, the commit author, and that the skills are in the repo under `skills/`. Example:

   ```
   Project: the balloon-pop repo at ~/projects/balloon-pop (git, local-only).
   Commit as Your Name <you@example.com>. Read AGENTS.md and ROADMAP.md
   before any work. Skills are in the repo under skills/.
   You work in a group with the Coder, Reviewer, and Writer agents.
   In the group, answer only when the message is for your role or you are named.
   ```

4. Create a group chat with the three agents. In Grok Bot this is a group with the three bots as members.

## Kickoff

Post one message in the group, not in an agent's private chat. Use @-mentions: in a group, an agent only acts when it is @-mentioned.

```
@Coder fill in ROADMAP.md and commit it, then start building. Destination: a
browser game where balloons drift by and players pop them, with pop animations
that are physically accurate to a real balloon bursting. It works single player
and multiplayer. Points go up until you hit 100, then you can play again.
@Reviewer review each commit Coder hands you. @Writer write the README once
there's something to run.
```

From there each agent hands off by @-mentioning the next one, as `AGENTS.md` describes under Handoffs. Watch the repo in VS Code Source Control or with `git log`. The agents do not stop to ask. Check the Open questions in `ROADMAP.md` for the assumptions they logged, and answer the ones you disagree with in the group.

## Roles in the group

- Coder writes the roadmap and the code, one small commit at a time.
- Reviewer reads each commit, runs a check, and reports a verdict. It fixes only when asked.
- Writer writes the README and keeps docs in step with the code. It does not touch code.

## Status

The setup and kickoff above are ready. The game and its commit history will be added here once the test run finishes.
