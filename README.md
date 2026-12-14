# macrotool.app

Public website for **macrotool**, Google Workspace add-ons by Raul Araw. Plain HTML/CSS/JS, no build step, hosted free on **GitHub Pages** (branch `main`, root) with the custom domain `macrotool.app`.

Status and next steps: [HANDOFF.md](HANDOFF.md). Rules for coding agents: [AGENTS.md](AGENTS.md).

## Pages

| URL | File | Used for |
| --- | --- | --- |
| `/` | `index.html` | Home, app list, developer profile |
| `/apps/tab-transfer/` | `apps/tab-transfer/index.html` | Tab Transfer product page, pricing, permissions table, FAQ (Marketplace "Application URL", OAuth home page) |
| `/apps/tab-transfer/help/` | `apps/tab-transfer/help/index.html` | Setup guide; the add-on's in-app **?** links point at its anchors (Marketplace "Setup" and "Help" URL) |
| `/apps/tab-transfer/thanks/` | `apps/tab-transfer/thanks/index.html` | After-payment page; reads payment status from `https://api.macrotool.app/v1/session` |
| `/checkout/` | `checkout/index.html` | Paddle inline checkout (Paddle's default payment link) |
| `/privacy/` | `privacy/index.html` | Privacy Policy (Marketplace + OAuth consent screen) |
| `/terms/` | `terms/index.html` | Terms of Service (Marketplace + OAuth consent screen) |
| `/refunds/` | `refunds/index.html` | Refund Policy (required by Paddle) |
| `/support/` | `support/index.html` | Support (Marketplace "Support" and "Report issue" URL) |
| `/404.html` | `404.html` | Not-found page |

Shared files: `assets/css/style.css`, `assets/js/main.js`, `assets/js/qrcode.min.js` (qrcodejs 1.0.0, MIT, self-hosted), `assets/img/`. Also `CNAME`, `robots.txt`, `sitemap.xml`, `favicon.svg`.

## Hosting, domain and email

- **GitHub Pages:** Settings → Pages → Deploy from a branch, `main` / `(root)`, custom domain `macrotool.app`, Enforce HTTPS on. A push to `main` is live within a minute or two.
- **DNS:** macrotool.app is registered at Namecheap but its **nameservers point to Cloudflare** (since Nov 18, 2026; Free plan, account raularaw@gmail.com). Records are "DNS only" (grey cloud): four GitHub Pages A records on `@`, `www` CNAME to `raularaw.github.io`, and `api` is the Cloudflare Worker custom domain for `macrotool-api`.
- **Email:** Cloudflare Email Routing forwards support@, raul@ and billing@macrotool.app to raularaw@gmail.com.
- **Search Console:** domain property `macrotool.app`, verified with the same Google account (needed for the OAuth authorised domain).

## Working locally

Same folder on both machines (work PC `raulworkpc`, laptop `raul-laptop`):

```powershell
cd "C:\APPSCRIPT Stuffs\Google MARKETPLACE Projects"
git clone https://github.com/raularaw/macrotool-website.git
cd macrotool-website
python -m http.server 8080      # or: npx.cmd serve .
```

Open http://localhost:8080. Links are relative, so pages work from any local server.

## Adding a new app

Copy `apps/tab-transfer/` to `apps/<new-app>/`, edit the copy, add a card in the `#apps` section of `index.html`, a section in `privacy/index.html`, and the new URLs in `sitemap.xml`.
