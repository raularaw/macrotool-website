# macrotool.app website: agent rules

Read [HANDOFF.md](HANDOFF.md) first (status, what is pending, how it ties to the add-ons). Page list and hosting: [README.md](README.md).

## Project
- Static site, no build step, no framework. Every page is a full HTML file; header and footer are repeated in each page, so a nav or footer change must be made in **every** `*.html`.
- Shared CSS in `assets/css/style.css`, shared JS in `assets/js/main.js`. Links between pages are **relative** (`../privacy/`), never absolute paths starting with `/` (except in `404.html`, which GitHub serves at any depth).
- Deployed by GitHub Pages from `main`. Anything pushed to `main` is public within minutes.
- Local folder on both machines: `C:\APPSCRIPT Stuffs\Google MARKETPLACE Projects\macrotool-website`.

## Hard rules
- **The site must match the shipped add-on.** Prices, plan features, permission (scope) names and wording, and guide steps are checked by Google's OAuth and Marketplace reviewers against the app. When Tab Transfer changes (see `raularaw/tab-transfer`, `HANDOFF.md` and `docs/HISTORY.md`), update the product page, guide, pricing, privacy and terms in the same change.
- **Guide anchors are an API.** The add-on's in-app **?** buttons link to `apps/tab-transfer/help/#...` anchors. Never rename or remove an `id` on the guide page without checking the add-on source (`grep -r "help/#" ` in the tab-transfer repo).
- Privacy, terms and refunds are legal pages: change only what's needed, update their "Last updated" date, and tell Raul what changed.
- Paddle client tokens in `checkout/index.html` (`live_...`, `test_...`) are public by design. Never put a Paddle API key, webhook secret or any other secret in this repo (it is public).
- User-facing text: plain English, **no em dashes**. Google product names in store copy carry ™ (not needed on the site).
- Keep `sitemap.xml` in sync with real pages.
- No trackers, analytics or cookies: the privacy page says the site uses none.

## Habits
- `git pull` before work. For anything more than a typo, use a branch and a pull request so Raul can review before it goes live; merge to `main` to publish. Delete the branch after merging.
- Preview locally (`python -m http.server 8080`) at desktop and phone width (no horizontal scroll at 375 px) before pushing.
