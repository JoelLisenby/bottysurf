# Example: static site

The end state of the session in [`TUTORIAL.md`](../../TUTORIAL.md), a one-page static site for a fictional writing group.

```
static-site/
  README.md
  ROADMAP.md
  public/
    index.html
```

- `public/index.html` is the whole site: hand-written HTML5 with a little inline CSS. No build step.
- `ROADMAP.md` shows the roadmap after the session: destination, done work, next steps, and logged assumptions under "Open questions".
- The project's `AGENTS.md` would sit next to `ROADMAP.md`. It is omitted here because it is the unchanged template.

## Deploy

Only `public/` goes to the server. Dry run from this folder:

```
rsync -avzn --chmod=D755,F644 --exclude '.git' --exclude '.env' --exclude '*.pem' --exclude '*.key' --exclude '.stfolder' --exclude '.stversions' --exclude '~syncthing~*' -e ssh ./public/ user@host:/var/www/site/
```

Read the output, then run the same command without `-n` to apply.
