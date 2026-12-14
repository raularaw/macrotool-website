# macrotool.app website: handover (2026-12-14)

Moving from Claude (cloud sessions) to **Antigravity, working locally** on both Windows machines. Rules for the agent: [AGENTS.md](AGENTS.md). Pages and hosting: [README.md](README.md).

The site is the public face of the macrotool add-ons and is part of Google's review: the OAuth consent screen and the Marketplace listing link to its home, privacy, terms, help and support pages.

## 1. Where things are (same paths on both machines)

| | Work PC | Laptop |
|---|---|---|
| Device name | `raulworkpc` | `raul-laptop` |
| Projects root | `C:\APPSCRIPT Stuffs\Google MARKETPLACE Projects\` | same |
| **This repo** | `...\macrotool-website\` (not cloned yet on Dec 14; see README "Working locally") | same |
| Tab Transfer add-on + licence Worker | `...\Tab Transfer Final\` (repo `raularaw/tab-transfer`, private) | same |
| Doc Extract add-on | `...\Doc Extract\` (repo `raularaw/doc-extract`, private) | same |

GitHub: **`raularaw/macrotool-website`** (public, required for free GitHub Pages), branch `main` = live site.

## 2. Status (Dec 14, 2026)

- Live and in sync with **Tab Transfer v3.10.0** (PR #31, Nov 27): `spreadsheets.currentonly` in the permissions table, **Watch** instead of scheduled runs, pricing Free / Pro $18.99 / Ultra $26.99 / Pro→Ultra $8, one-time, 15-day trial.
- Payments: `/checkout/` opens Paddle inline (live token, and the sandbox token when the Worker returns `env=sandbox`); `/apps/tab-transfer/thanks/` shows the result from `api.macrotool.app`. Refund policy at `/refunds/` (14 days).
- Legal pages last updated **Nov 18, 2026** (Paddle as Merchant of Record, operator Raul Manongsong Araw).
- The "Coming soon" badge was removed (PR #30). There is no Marketplace Install button yet: "Install & set up" points at the guide.
- Doc Extract has no page yet.

## 3. Next steps

1. **Fix leftover v3.9 wording** (v3.10.0 removed the automatic continuation trigger; "Move rows now" keeps going while the sidebar is open, trigger runs leave the rest for the next event or Move rows now). Three places in `apps/tab-transfer/index.html`:
   - feature card: "...continues a minute later, so nothing is half-moved or emailed twice."
   - "Under the hood" list: "Huge batches pause before Google's 6-minute limit and finish on their own a minute later"
   - FAQ "Does it work with very large sheets?": "...then continues automatically about a minute later..."
   (The guide has no such wording.) Check the replacement wording against `docs/SCOPE-CHANGE-PLAN.md` in the tab-transfer repo.
2. **After Marketplace approval** of Tab Transfer: add Install buttons (product page hero, home card, guide "Install" step) linking to the listing URL.
3. **Doc Extract page** when that add-on is close to launch: copy `apps/tab-transfer/`, add a home card, a privacy section (Gemini with the user's own key; document content goes only to Google), sitemap entries.
4. Housekeeping: 32 merged branches are still on GitHub (`add-linkedin`, `api-domain`, `checkout-*`, `listing-assets`, ...). Delete them on GitHub → Branches once nothing is open.
5. Search Console: submit `https://macrotool.app/sitemap.xml` (Sitemaps → Add) if not done yet.

## 4. Things that are easy to break

- **Guide anchors:** the add-on links to 19 different `help/#...` anchors. Renaming an `id` breaks a **?** button inside the published add-on (which can only be fixed by a new Apps Script version and Marketplace update).
- **Permission wording:** the permissions table must list exactly the scopes in the add-on's `appsscript.json`, with Google's own consent-screen wording.
- **Prices:** must match the Paddle price IDs in `macrotool-api/wrangler.toml` (tab-transfer repo) and the add-on's plan picker.
- **Search Console "Alternate page with proper canonical tag":** expected; duplicate addresses (www, http, `index.html`) point Google at each page's clean canonical URL. Not a problem.
