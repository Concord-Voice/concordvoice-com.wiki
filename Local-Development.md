```bash
npm install
npm run dev        # http://localhost:4321
```

Build and check the production output:

```bash
npm run build      # writes ./dist
npm run preview    # serves the build locally
npm test           # unit tests for src/ and scripts/
```

`npm run build` first runs `scripts/resolve-release.mjs`. It asks GitHub for the newest desktop release so the download page shows the right version and files. It needs network access.

## Where things are

| Path | What it holds |
| --- | --- |
| `src/pages/` | One file per page: home, download, pricing, self-hosting, and more |
| `src/pages/blog/_posts/` | Published blog posts in Markdown |
| `src/pages/drafts/` | Pages that are not live yet |
| `src/legal/` | Terms of service, privacy policy, and license text |
| `src/styles/global.css` | Brand colors, type, and motion |
| `public/brand/` | Logos and the moon-and-two-stars symbol |
