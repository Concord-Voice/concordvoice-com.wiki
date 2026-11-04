## Normal changes

1. Open a pull request. Cloudflare Pages builds it and posts a preview URL.
2. Merge to `main`. Cloudflare Pages builds and deploys the live site.

## New app releases

The download page picks up the newest desktop release **at build time**. A new release does not appear on the site until the site builds again.
A Cloudflare Pages deploy hook triggers that rebuild after each release. If the download page shows an old version, the rebuild did not run. Rebuild `main` from the Cloudflare dashboard, then check the page. Wiring details are in [docs/auto-version-deploy-hook.md](https://github.com/Concord-Voice/concordvoice-com/blob/main/docs/auto-version-deploy-hook.md).

## Manual deploy (fallback)

```bash
npx wrangler login     # one time; use Chrome, because Safari blocks the localhost callback
npm run build
npx wrangler pages deploy dist
```
