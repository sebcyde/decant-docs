# Security and data handling

How Decant handles your data, for security reviews and questionnaires. Every
answer describes how the app actually works today.

| Question | Answer |
|---|---|
| Platform | Atlassian Forge. All code runs on Atlassian's infrastructure. |
| Runs on Atlassian eligible? | Yes, confirmed by the Forge CLI on deploy. |
| Does the app store end-user data? | Macro markdown is stored in the Confluence page itself. Git sync stores mapping and status records in Forge storage for your site (see the privacy policy). |
| Where is data stored? | Inside Atlassian, following the site's data residency. No external storage. |
| Does the app send data outside Atlassian? | No. There are no egress permissions or remotes in the manifest. |
| How does git sync get files without egress? | Your CI pushes files to Decant's web trigger. It is a static web trigger, which can only return fixed status responses. |
| Repository credentials | None. Decant never connects to git hosts. |
| Sync authentication | A random per-sync token sent as a Bearer header. Only its SHA-256 hash is stored. Tokens can be replaced or revoked at any time. |
| Personal data processed | None stored. Decant does not store names, emails or account IDs. |
| Data read but not stored | Page content, when a user imports into or exports a page; page edit permission for the current user. |
| Scopes requested | `storage:app`, `read:confluence-content.permission`, `read:page:confluence`, `write:page:confluence`, `read:blogpost:confluence`, `write:blogpost:confluence` |
| Access control | Imports and exports run as the signed-in user, so Confluence enforces their permissions. Setting up, renewing or stopping a sync requires edit permission on the page, checked on the server. |
| Content safety | Rendered markdown is sanitised; raw HTML in markdown is shown as text. Links and images with unsafe schemes are removed. |
| Isolation between customers | Forge storage is isolated per installation. |
| Data retention | Sync records are deleted when the sync is stopped or the app uninstalled (per Forge's retention policy). |
| Analytics or tracking | None. |
| Third-party sub-processors | None besides Atlassian. |
| Logging | Errors are logged to Forge's app logs without page content. |
| Vulnerability reporting | sebcyde@hotmail.com |
| Developer access to customer data | None. |
