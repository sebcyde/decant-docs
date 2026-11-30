# Sync from Git

Keep a docs folder in git and a tree of Confluence pages in step. Your CI
pipeline pushes the markdown to Confluence whenever it changes.

- Works with GitHub, GitLab and Bitbucket, including private repositories.
- Decant never connects to your repository and keeps no access to it: CI sends
  the files.
- Synced pages are normal Confluence pages: searchable and readable in the
  mobile app.

## Set it up

1. Create (or pick) the page the docs should live under.
2. Open **•••** › **Apps** › **Sync from Git** and click **Set up sync**.
3. Add two secrets to your repository: **DECANT_URL** and **DECANT_TOKEN**.
   Copy the token straight away: it is shown only once.
4. Choose your CI system, enter the folder to sync (default `docs`), and copy
   the pipeline into your repository:
   - GitHub: `.github/workflows/decant.yml`
   - GitLab: add the job to `.gitlab-ci.yml`
   - Bitbucket: `bitbucket-pipelines.yml`
5. Push a change. The pages appear within a minute.

The pipeline runs a short Python script with no extra packages. You can also
run it yourself: set `DECANT_URL`, `DECANT_TOKEN` and `DECANT_PATH`, then run it
from the repository root.

## How files become pages

- Each markdown file becomes a page under the page you chose.
- Each folder becomes a parent page. A folder's `README.md` or `index.md`
  becomes that folder's page.
- A file's first heading becomes its page title; otherwise the file name is
  used.
- Links between files point to the synced Confluence pages.
- Diagrams and maths stay live.
- Every synced page starts with a note linking to its source file.

Edit the files in git, not in Confluence: the next sync replaces changes made
on the page. Files that haven't changed are skipped.

## The sync report

**Sync from Git** shows the last sync: when it ran, the commit, and how many
pages were created, updated or unchanged. Files that failed are listed with the
reason. Files removed from the repository are listed too; their pages are kept
so nothing disappears unexpectedly, and you can archive them.

## Tokens

- **New token** replaces the token; the old one stops working immediately.
- **Stop syncing** removes the sync and its token. The pages stay.
- Decant stores only a scrambled form (a hash) of the token.

## Images

Relative image paths point to the image in your repository. They appear when
the repository is public. For private repositories, use images hosted on the
web (https).
