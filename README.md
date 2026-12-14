# Cloudborne Mac Cloud storefront (`mac.cloudborne.cn`)

Single static page (`index.html`, no build step, zero external assets) for renting dedicated Apple Silicon Mac hosts (M4, M6, upgraded 24GB–32GB workstations, and flagship M4 Max 128GB/2TB) in Singapore and the United States, with Personal Account bundles (Pro / Max / Ultra + optional Ban-Replacement Cover), Claude Team seat bundles, pure hardware rentals, and enterprise bulk / colocation options.

- Chinese / English toggle (`?lang=zh|en`), USD / CNY display reference toggle (`?cur=usd|cny`, `1 USD ≈ ¥7.2` reference, console settles in USD), and Light / Dark / System theme shared with Console via `cb-mac-theme` (with View Transitions circular reveal).
- All self-service plans require **$0 deposit** and settle online via `https://console.mac.cloudborne.cn/checkout` (Stripe Card & WeChat Pay, auto-allocation upon payment).
- Pricing (`CATALOG` in `index.html`, USD excl. tax; quarterly -10% and yearly -20% discounts apply to Mac hardware only):
  - **Personal Account** (dedicated Mac + isolated individual subscription + dedicated static IP):
    - `personal_pro`: **$129/mo** ($357/qtr, $1,308/yr); optional Ban-Replacement Cover **+$20/mo** → **$149/mo** ($417/qtr, $1,548/yr)
    - `personal_max` (5×): **$229/mo** ($657/qtr, $2,508/yr); optional Ban-Replacement Cover **+$60/mo** → **$289/mo** ($837/qtr, $3,228/yr)
    - `personal_ultra` (20×): **$349/mo** ($1,017/qtr, $3,948/yr); optional Ban-Replacement Cover **+$110/mo** → **$459/mo** ($1,347/qtr, $5,268/yr)
  - **Team Seat**:
    - `std_bundle`: **$149/mo** ($417/qtr, $1,548/yr)
    - `prem_bundle`: **$398/mo** ($1,164/qtr, $4,536/yr)
  - **Mac Only (Standard Pool — M4 / M6 16GB / 256GB)**:
    - `mac_only`: **$99/mo** ($267/qtr, $948/yr)
- Live standard-pool and per-spec ready inventory is fetched non-blockingly from `https://console.mac.cloudborne.cn/api/public/availability` (2.8s timeout, graceful fallback to `{ regions }` or static labels) and rendered across the hero cluster pill + popover, metric strip, SG / US region switcher, and multi-spec hardware matrix.
- Highlights current connection stack (UU Remote, self-hosted Singapore RustDesk relay, on-demand zero-MITM multi-active OpenSSH jump gateway for Cursor / VS Code Remote-SSH & VNC-over-SSH) and enterprise bulk / formal invoicing / `$39/mo` bring-your-own-Mac colocation.
- Legal pages live at `/terms/`, `/privacy/`, and `/refund/`.
- Unlisted private page `split/index.html` remains unlinked and `noindex`.
- Preview: open `index.html` directly or run `python3 -m http.server` in this folder.
- Deploy: GitHub Pages from `Jaaay50/cloudborne-mac-mini` `main` root (`CNAME` → `mac.cloudborne.cn`). **Order dependency**: deploy `cloudborne-mac-console` (`v0.11.2+` with spec-level `/api/public/availability`) to SG2 before or together with pushing this storefront to `main`.

## Acceptance before and after a push

Verify with headless Chrome (Playwright) at 1440, 1024, 390, and 360 px in Chinese and English, Light and Dark: zero horizontal scroll and zero console/page errors; `T.zh` and `T.en` share identical keys; switching region (`sg` / `us`), currency (`usd` / `cny`), cycle (`m` / `q` / `y`), category (`personal` / `team` / `mac`), workbench scene (`claude` / `ssh` / `desktop`), high-spec variant selector, and the Ban-Replacement Cover toggle updates rendered prices, spec cards, and Console checkout URLs (`region`, `plan`, `cycle`, `ins`, `qty`, `lang`); `/terms/`, `/privacy/`, and `/refund/` reflect `$0` deposit and current cover rules. After pushing `main`, wait for GitHub Pages (`gh api repos/Jaaay50/cloudborne-mac-mini/pages/builds/latest`) and confirm live `https://mac.cloudborne.cn/` is byte-identical to local `index.html`.
