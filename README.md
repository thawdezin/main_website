# thawdezin.com

The source for Thaw De Zin's personal brand website: a fast, buildless static site focused on professional credibility, product discovery, and SEO.

## Run locally

No install or build is required.

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Deployment

The production target is Cloudflare Workers Static Assets. Until the custom domain is ready, deployments use the project's `*.workers.dev` address. The clean tip-jar URL is `/donate`, which Cloudflare serves from `donate.html`; use `donate.html` for `file://` previews.

```bash
npm install
npm run deploy
```

**Full step-by-step guide: [`DEPLOY.md`](DEPLOY.md)** — covers the one-time Cloudflare login, the daily deploy command, local preview, rollback, and what must never be published.

The root asset directory is intentional. `.assetsignore` ensures development files and Git metadata are never published as website assets. Add the custom domain in Cloudflare only after its registration and DNS configuration are ready.

## Support

All payment details live on `donate.html` — Myanmar wallets first (one number, `09797990911`, account name `Thaw De Zin`), crypto second with USDT on TRON as the primary chain. The homepage `#support` block only links there. Both pages carry a mandatory anti-scam notice. **Never place a wallet address or phone number in any other file**, including `llms.txt` and repo documents.

## Structure

- `index.html` — homepage, cross-platform app carousel, metadata, Open Graph, and Person structured data
- `donate.html` — optional tip jar: Myanmar wallet transfers (KBZ Pay, Wave Pay, AYA Pay, CB Pay, Citizens Pay) first, crypto second with USDT on TRON as the primary chain
- `ybs.html` — DD BitePu YBS app guide with FAQ and `MobileApplication` structured data
- `yangon-bus-app.html` — companion intent page for Yangon bus app searches
- `burmese-chess.html` — Burmaland download page for Burmese chess, with mobile and desktop install links
- `assets/app-icons/` — store icons used by the homepage carousel
- `styles.css` — responsive visual system and motion
- `script.js` — mobile navigation, progressive reveal behavior, and carousel controls
- `robots.txt` / `sitemap.xml` — search engine discovery
- `llms.txt` — curated, markdown-formatted entry point for AI agents; linked from every page with `rel="describedby"`

## Design

The visual system follows `thaw_de_zin_portfolio_theme_ui_ux_upgrade_spec.md`: warm alabaster surfaces, charcoal type, jade accents and an obsidian contact/footer stage. All tokens live at the top of `styles.css`; no build step or animation library is required.

## SEO / AI visibility notes

Search intent is targeted with visible, sourced content and machine-readable schema — not hidden keyword text, which Google treats as spam. Update `ybs.html` when store ratings, versions, or route data change, and keep the visible FAQ answers identical to the `FAQPage` JSON-LD on both guide pages. `burmese-chess.html` mirrors the download layout from `thawdezin.vercel.app/chess` using verified store and GitHub installer links. `llms.txt` follows the llms.txt v2 format as a small, factual map for agents; it is a discovery aid, not a Google Search ranking factor, so keep every claim consistent with the visible pages and `Person` schema.

## House ads feed

Netlify serves the JSON feed at `https://thawdezin.netlify.app/ads` through a
rewrite to `ads.json`. Use `/ads.json` when previewing with the static Python
server.

The response has `schemaVersion: 1` and a `campaigns` array. Each campaign has a
stable `id`, display `title`, Burmese `message`, HTTPS WebP `imageUrl`, and
platform-specific `androidUrl` and `iosUrl` store destinations. A store URL can
be omitted for a single-platform campaign. Clients should show only campaigns
with a URL for the current platform. An empty array disables house ads.

Edit `ads.json` to change the inventory. After a Netlify deploy, Flutter clients
can use the remote icon URL with their own banner, native, or full-screen
layout. The app should handle an unavailable feed or image gracefully.

### App directory

`/apps` is the static catalog. Mobile and web clients can GET
`https://thawdezin.com/apps.json` for the full JSON array. Each entry has
`id`, `name`, `tagline`, `icon`, and `platforms`. The optional
`playstore` and `appstore` fields are present only for listed platforms.
When adding or changing an app, update the homepage carousel, `apps.html`,
and `apps.json` together.
