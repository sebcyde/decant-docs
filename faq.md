# FAQ and troubleshooting

**Where does Decant keep my markdown?**
Inside your Confluence pages. Each macro's markdown is saved in the page itself,
so page history, copies and exports work as usual. Git sync keeps a small record
of which file maps to which page, in your site's Forge storage.

**Does Decant send data outside Atlassian?**
No. Decant runs entirely on Atlassian Forge and is eligible for Atlassian's Runs
on Atlassian programme. Git sync works by your CI sending files in, never by
Decant reaching out.

**Is markdown inside the macro searchable?**
Confluence search does not index macro content. To make markdown searchable,
use **Import markdown** or **Sync from Git**, which create normal Confluence
content.

**Why do images show as links inside the macro?**
Loading images from other websites would mean the app connecting outside
Atlassian. Imported and synced pages show web images normally.

**Can I see Decant pages in the Confluence mobile app?**
Imported and synced pages, yes. The mobile app doesn't display any app macros
yet, so macro content shows on the web only.

**My diagram shows an error.**
Mermaid shows the first line of the error with the diagram source. Check the
syntax at mermaid.js.org; the preview in the editor updates as you fix it.

**The sync pipeline failed with 401.**
The token is wrong or was replaced. Open **Sync from Git**, click **New token**
and update the `DECANT_TOKEN` secret.

**The sync finished with problems (207).**
Some files failed. **Sync from Git** lists each file and the reason, for example
when the app can't write to a restricted page.

**How do I stop a page from syncing?**
Open **Sync from Git** on the page you set it up on and choose **Stop
syncing**. The pages are kept.

**What happens if our licence ends?**
Existing content stays readable. Editing macros, importing and syncing stop
until the licence is renewed.

Anything else? See [Support](support.md).
