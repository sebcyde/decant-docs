# Decant privacy policy

_Last updated: 30 November 2026_

This policy explains what information Decant, a Confluence Cloud app published
by Sebastian Cyde ("we", "us"), handles and how.

## What Decant is

Decant adds markdown to Confluence Cloud: a markdown macro, importing and
exporting markdown, and syncing markdown from git. It runs on Atlassian Forge,
Atlassian's app platform, and all of its code runs and stores data inside
Atlassian's cloud.

## Information Decant handles

**Markdown macros.** The markdown you write in a Decant macro is saved inside
the Confluence page, like any other page content. Decant does not keep its own
copy.

**Importing.** Markdown you import becomes ordinary content on your Confluence
pages. Files you choose are read in your browser; the files themselves are not
uploaded or kept.

**Exporting.** Decant reads the page and converts it to markdown in your
browser. Nothing is stored.

**Git sync.** When you set up a sync, Decant stores, in your Atlassian site's
own Forge storage:

- the ID of the page the sync belongs to, its space, and your site's address
- a hash of the sync token (never the token itself) and its last four characters
- for each synced file: its path in the repository, the Confluence page made for
  it, the page title, and a fingerprint of the content to skip unchanged files
- a summary of the last sync: time, repository name, commit, counts, and any
  error messages with the file paths they relate to

The markdown your CI sends is written to Confluence pages and is not kept
elsewhere.

## Information Decant does not collect

- No names, email addresses, account IDs or profile details.
- No analytics, tracking, cookies or advertising.
- No access to your git repositories: your CI decides what to send.

## Where data is processed and stored

All data stays inside Atlassian's infrastructure, in the region your Atlassian
site's data is hosted, under Atlassian's security and data residency controls.
Decant does not send data to any server outside Atlassian.

## Who can see it

Content Decant creates or shows follows your Confluence page permissions.
Pages created by git sync are created by the Decant app. We, the developer,
cannot access your content. Atlassian operates the infrastructure under its own
terms and privacy policy.

## Retention and deletion

Macro and page content lives in your pages and follows Confluence's own history
and deletion. Sync records are kept until you stop the sync or uninstall
Decant; stopping a sync deletes its records (the pages stay). When Decant is
uninstalled, Atlassian removes the app's stored data according to Forge's data
retention rules.

## Support requests

If you contact us for support, we use your message and contact details only to
help you, and keep them for as long as needed to resolve the request. Support
requests made through GitHub Issues are public and also subject to GitHub's
terms and privacy policy; email us instead for anything private.

## Your rights

Under UK data protection law (UK GDPR and the Data Protection Act 2018) you can
ask for access to, correction of, or deletion of personal data we hold about
you. Decant holds no personal data about Confluence users; for a support request
or any privacy question, contact sebcyde@hotmail.com.

If you are unhappy with how we handle your data, you can complain to the UK
Information Commissioner's Office (ico.org.uk).

## Changes

We will post any changes to this policy here and update the date above.

## Contact

Sebastian Cyde
sebcyde@hotmail.com
London, United Kingdom
