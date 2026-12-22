# Cloudborne Mac Cloud storefront (`mac.cloudborne.cn`)

Single static page (`index.html`, no build step, zero external assets) for renting dedicated Apple Silicon Mac hosts (M4, M6, upgraded 24GB–32GB workstations, and flagship M4 Max 128GB/2TB) in Singapore and the United States, plus enterprise bulk fleets and colocation.

- Chinese / English toggle (`?lang=zh|en`), USD / CNY display reference toggle (`?cur=usd|cny`, `1 USD ≈ ¥7.2` reference, console settles in USD), and Light / Dark / System theme shared with Console via `cb-mac-theme` (with View Transitions circular reveal).
- All self-service plans require **$0 deposit** and settle online via `https://console.mac.cloudborne.cn/checkout` (Stripe Card & WeChat Pay, auto-allocation upon payment).
- Pricing (`CATALOG` in `index.html`, USD excl. tax; quarterly -8% and yearly -20% discounts; defaults to Yearly; all managed subscription bundles retired from new sales):
  - **Dedicated Mac Only**:
    - `mac_only` (Standard Pool — M4 16GB / 256GB): **$129/mo** ($356/qtr, $1,238/yr; $103/mo eq. yearly)
    - `mac_only_m6` (Dedicated M6 Pool — M6 16GB / 256GB): **$150/mo** ($414/qtr, $1,440/yr; $120/mo eq. yearly)
- Live standard-pool and per-spec ready inventory is fetched non-blockingly from `https://console.mac.cloudborne.cn/api/public/availability` (2.8s timeout, graceful fallback to `{ regions }` or static labels) and rendered across the hero cluster pill + popover, metric strip, SG / US region switcher, and multi-spec hardware matrix.
- Highlights current connection stack (UU Remote, self-hosted Singapore RustDesk relay, on-demand zero-MITM multi-active OpenSSH jump gateway for Cursor / VS Code Remote-SSH & VNC-over-SSH) and enterprise bulk / formal invoicing / `$39/mo` bring-your-own-Mac colocation.
- Legal pages live at `/terms/`, `/privacy/`, and `/refund/` (retired legacy `/split` page removed).
- Preview: open `index.html` directly or run `python3 -m http.server` in this folder.
- Deploy: GitHub Pages from `Jaaay50/cloudborne-mac-mini` `main` root (`CNAME` → `mac.cloudborne.cn`). **Order dependency**: deploy `cloudborne-mac-console` (`v0.11.18+` with pure Mac only `MAC_ONLY` `$129/$356/$1,238`, `MAC_ONLY_M6` `$150/$414/$1,440`, all Personal & Team subscription bundles retired `active: false`, 12/42 sellable plans, and spec-level `/api/public/availability`) to SG2 before or together with pushing this storefront to `main`.

## Acceptance before and after a push

Verify with headless Chrome (Playwright) at 1440, 1024, 390, and 360 px in Chinese and English, Light and Dark: zero horizontal scroll and zero console/page errors; `T.zh` and `T.en` share identical keys; switching region (`sg` / `us`), currency (`usd` / `cny`), cycle (`m` / `q` / `y`), workbench scene (`terminal` / `ssh` / `desktop`), and high-spec variant selector updates rendered prices, spec cards, and Console checkout URLs (`region`, `plan`, `cycle`, `qty`, `lang`); zero Claude/Anthropic or retired bundle references appear anywhere in rendered DOM; `/terms/`, `/privacy/`, and `/refund/` reflect `$0` deposit and hardware SLA + neutral legacy terms. After pushing `main`, wait for GitHub Pages (`gh api repos/Jaaay50/cloudborne-mac-mini/pages/builds/latest`) and confirm live `https://mac.cloudborne.cn/` is byte-identical to local `index.html`.
