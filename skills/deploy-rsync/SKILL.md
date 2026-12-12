---
name: deploy-rsync
description: Use when deploying files to a Linux server. Covers rsync over SSH, dry runs, permissions, and excludes for git data and secrets.
---

# Deploy with rsync over SSH

Deploy only when asked. Deploy from the local repo to staging or production.

## Steps

1. Confirm what to deploy and the target path.
2. Dry run and read the output:
   ```
   rsync -avzn --chmod=D755,F644 --exclude '.git' --exclude '.env' --exclude '*.pem' --exclude '*.key' --exclude '.stfolder' --exclude '.stversions' --exclude '~syncthing~*' -e ssh ./build/ user@host:/var/www/site/
   ```
3. Check the dry run lists only the files you expect, and no secret files.
4. Run the same command without `-n` to apply.
5. Verify the live result (fetch the page or check the service).

## Notes

- The trailing slash on the source (`./build/`) means "contents of". The contents land directly in the target folder.
- Replace `./build/` with the folder that holds the files to publish, such as `./public/`.
- `--chmod=D755,F644` sets directories 755 and files 644 only on the files being deployed. Excluded secrets keep their existing server mode (600).
- Add excludes for files that belong in the repo but not on the server, such as `ROADMAP.md`, `AGENTS.md`, and `README.md`.

## --delete is opt-in

- `--delete` removes files on the server that are not present locally, which can include uploads, caches, and logs.
- Excludes protect excluded paths from deletion, but nothing else.
- Use it only when the target must be a true mirror, and only after reading the dry run output.

## Rules

- Always dry run first.
- Always exclude `.git`, secrets, and local sync junk.
- Never print passwords, keys, or secret file contents.
- Never edit files directly on the server.
