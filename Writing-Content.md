## Blog posts

Add a Markdown file to `src/pages/blog/_posts/`. Start it with this front matter:

```yaml
---
title: "Your title"
description: "One or two sentences for the post list and search results."
pubDate: 2026-11-04
category: "Company"
tags: ["company"]
readingTime: 5
slug: "your-title"
---
```

The `slug` becomes the URL: `/blog/your-title`.

## Draft pages

Put a page that is not ready under `src/pages/drafts/`. The production build strips every draft, so nothing there goes live by accident.
During `npm run dev`, a draft also answers at its final address. Add its slug to `DRAFT_SEGMENTS` in `src/middleware.ts` for that to work, and remove the slug when you promote the page.

To promote a draft, move it out of `src/pages/drafts/` to its final place.

## Legal documents

`/terms` and `/privacy-policy` render from `src/legal/terms-of-service.md` and `src/legal/privacy-policy.md`. Edit the Markdown, not the page. These files must match the app's own copies, so change them together.

## House rules

* No third-party trackers, scripts, or fonts from a CDN. Fonts and brand assets live in this repository.
* This repository is public. Do not name other chat products in new pages or posts. Describe the behavior instead.
