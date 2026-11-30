# Importing and exporting

## Import markdown

**Import markdown** turns markdown into normal Confluence content: searchable,
editable in the Confluence editor, and visible in the mobile app.

1. Open the page, then **•••** › **Apps** › **Import markdown**.
2. Paste markdown, or choose one or more `.md` files.
3. Choose where it goes:
   - **Add to the end of this page**
   - **Replace this page's content** (the old content stays in page history)
   - **Create a new child page** (one per file when you choose several)
4. Check the preview and click **Import**.

How markdown becomes Confluence content:

| Markdown | Confluence |
|---|---|
| headings, lists, quotes, tables, code | the same native elements |
| task lists | Confluence tasks |
| callouts (`> [!NOTE]`) | info, success, note, warning and error panels |
| images from https addresses | images on the page |
| diagrams and maths | live Decant macros (or code blocks if you untick the option) |
| a file's first heading | the page title, for new pages |

## Export as markdown

**•••** › **Apps** › **Export as markdown** shows the page as markdown, ready
to **Copy** or **Download .md**.

Most content converts cleanly, including panels (as callouts), tasks, tables,
code, links, mentions, dates and status lozenges. Decant macros export as their
markdown. Attached images and other apps' macros can't be represented in
markdown, so the export notes where they were.

## PDF and Word

When a page is exported to PDF or Word, Decant macros are included as normal
text, tables and code.
