# Tutorial: a one-page static site

One session from an empty folder to production, using bottysurf. The project is a single HTML page with inline CSS. No build step, no dependencies.

The end state of this session is in [`examples/static-site/`](examples/static-site/).

## 1. Create the local repo

```
mkdir harbor-notes
cd harbor-notes
git init
```

## 2. Add the bottysurf files

Copy `AGENTS.md` and `ROADMAP.md` from bottysurf into `harbor-notes/`.

```
harbor-notes/
  AGENTS.md
  ROADMAP.md
  public/
```

## 3. Set up the agent

In your AI provider's app (for example Grok Bot, or any provider chat app with agents and skills):

1. Create an agent and paste `agents/coder.md` into its profile or description.
2. Load `skills/roadmap/SKILL.md`, `skills/git/SKILL.md`, `skills/code-style/SKILL.md`, and `skills/deploy-rsync/SKILL.md` into the app's skills feature.
3. Point the agent at the `harbor-notes` folder.

## 4. Ask the bot to write the roadmap

```
Read AGENTS.md. Fill in ROADMAP.md for this project: a one-page static site
for Harbor Notes, a small local writing group. It should say what the group is,
when it meets, and how to join. Deploy to staging, then production. Commit it.
```

The agent fills in `ROADMAP.md` and commits it:

```markdown
## Destination

A one-page static site for Harbor Notes, a small local writing group: what it is, when it meets, and how to join.

## Next steps

- [ ] Build public/index.html
- [ ] Deploy to staging
- [ ] Deploy to production
```

Read it and correct anything off. You can also write it by hand if you prefer.

## 5. Give the first instruction

```
Read AGENTS.md and ROADMAP.md. Build the Harbor Notes page as public/index.html:
hand-written HTML with a little inline CSS, no build tools. Include a short
intro, the meeting time (Tuesdays 7 PM at the harbor library), and how to
get in touch. Commit in small steps and keep the roadmap current.
```

## 6. What the agent does

It reads the rules and the roadmap, then works in small commits. Each commit includes the matching `ROADMAP.md` update.

No contact email was given, so the agent does not stop to ask. It uses a placeholder and logs the assumption:

```markdown
## Open questions

- No contact email was given. Used hello@example.com as a placeholder.
- No color preference was given. Used a plain light theme with dark text.
```

Sample history after the build (example output):

```
$ git log --oneline
c3d4e5f Add contact section and log placeholder email
a1b2c3d Add meeting details and inline styles
9f8e7d6 Add public/index.html with intro
4a5b6c7 Add bottysurf rules and roadmap
```

## 7. Watch it in VS Code

Open `harbor-notes` in VS Code. As the agent commits, the changes show up:

- **Source Control** panel: the working changes and recent commits.
- Click a commit to see its diff, including the `ROADMAP.md` update.
- History: a Git Graph-style view or `git log --oneline` in the terminal.

## 8. Review the open questions

Open `ROADMAP.md` and read "Open questions". Answer them in one message:

```
Contact email is notes@harbor-notes.example. Keep the plain light theme.
Update the page and the roadmap.
```

The agent applies the answers, removes the resolved lines, and commits.

## 9. Deploy to staging

Ask the agent, or run it yourself:

```
The page looks good locally. Deploy public/ to staging.
```

Dry run first:

```
rsync -avzn --chmod=D755,F644 --exclude '.git' --exclude '.env' --exclude '*.pem' --exclude '*.key' --exclude '.stfolder' --exclude '.stversions' --exclude '~syncthing~*' -e ssh ./public/ user@staging-host:/var/www/staging/
```

Example output of the dry run:

```
sending incremental file list
./
index.html

sent 132 bytes  received 25 bytes  314.00 bytes/sec
total size is 1,024  speedup is 6.52 (DRY RUN)
```

Read it. Only `index.html` is listed. Apply by running the same command without `-n`.

Verify: open the staging URL in a browser and check the page and the contact email.

## 10. Promote to production

Same steps, different target:

```
Staging looks right. Deploy public/ to production.
```

```
rsync -avzn --chmod=D755,F644 --exclude '.git' --exclude '.env' --exclude '*.pem' --exclude '*.key' --exclude '.stfolder' --exclude '.stversions' --exclude '~syncthing~*' -e ssh ./public/ user@host:/var/www/site/
```

Read the dry run, run it again without `-n`, then open the production URL and verify.

`--chmod=D755,F644` sets 755 on directories and 644 on files for the deployed files only. There is no separate chmod step.

## 11. Optional extras

- **Private remote:** if the repo has a private remote, the agent pushes after each commit. Otherwise it stays local-only.
- **Syncthing backup:** if you use Syncthing, sync `harbor-notes` to a backup server or another destination. It is separate from the workflow and not needed for the agent or deploys.
