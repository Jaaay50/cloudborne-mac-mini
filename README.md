# Cloudborne Mac Cloud storefront (`mac.cloudborne.cn`)

Single static page (`index.html`, no build step, zero external assets) for renting dedicated Apple Silicon Mac hosts (M4, M6, upgraded 24GB–32GB workstations, and flagship M4 Max 128GB/2TB) in Singapore and the United States, with Personal Account bundles (Pro / Max / Ultra + optional Ban-Replacement Cover), Claude Team seat bundles, pure hardware rentals, and enterprise bulk / colocation options.

- Chinese / English toggle (`?lang=zh|en`), USD / CNY display reference toggle (`?cur=usd|cny`, `1 USD ≈ ¥7.2` reference, console settles in USD), and Light / Dark / System theme shared with Console via `cb-mac-theme` (with View Transitions circular reveal).
- All self-service plans require **$0 deposit** and settle online via `https://console.mac.cloudborne.cn/checkout` (Stripe Card & WeChat Pay, auto-allocation upon payment).
- Pricing (`CATALOG` in `index.html`, USD excl. tax; quarterly -8% and yearly -20% discounts apply to plan rent, excluding optional cover; defaults to Yearly + Cover ON on Personal plans):
  - **Personal Account** (dedicated M4 Mac + isolated individual subscription + dedicated static IP):
    - `personal_pro` (M4 `$99` + Pro `+$68`): **$167/mo** ($461/qtr, $1,603/yr); optional Ban-Replacement Cover **+$20/mo** → **$187/mo** ($521/qtr, $1,843/yr)
    - `personal_max` (5×): **$229/mo** ($632/qtr, $2,198/yr); optional Ban-Replacement Cover **+$60/mo** → **$289/mo** ($812/qtr, $2,918/yr)
    - `personal_ultra` (20×): **$349/mo** ($963/qtr, $3,350/yr); optional Ban-Replacement Cover **+$110/mo** → **$459/mo** ($1,293/qtr, $4,670/yr)
  - **Team Seat**:
    - `std_bundle`: **$149/mo** ($411/qtr, $1,430/yr)
    - `prem_bundle`: **$398/mo** ($1,098/qtr, $3,821/yr)
  - **Mac Only**:
    - `mac_only` (Standard Pool — M4 16GB / 256GB): **$99/mo** ($273/qtr, $950/yr)
    - `mac_only_m6` (Dedicated M6 Pool — M6 16GB / 256GB): **$115/mo** ($317/qtr, $1,104/yr)
- Live standard-pool and per-spec ready inventory is fetched non-blockingly from `https://console.mac.cloudborne.cn/api/public/availability` (2.8s timeout, graceful fallback to `{ regions }` or static labels) and rendered across the hero cluster pill + popover, metric strip, SG / US region switcher, and multi-spec hardware matrix.
- Highlights current connection stack (UU Remote, self-hosted Singapore RustDesk relay, on-demand zero-MITM multi-active OpenSSH jump gateway for Cursor / VS Code Remote-SSH & VNC-over-SSH) and enterprise bulk / formal invoicing / `$39/mo` bring-your-own-Mac colocation.
- Legal pages live at `/terms/`, `/privacy/`, and `/refund/`.
- Unlisted private page `split/index.html` remains unlinked and `noindex`.
- Preview: open `index.html` directly or run `python3 -m http.server` in this folder.
- Deploy: GitHub Pages from `Jaaay50/cloudborne-mac-mini` `main` root (`CNAME` → `mac.cloudborne.cn`). **Order dependency**: deploy `cloudborne-mac-console` (`v0.11.14+` with `PERSONAL_PRO` re-enabled at `$167/$461/$1,603` + `+$20/mo` cover, `MAC_ONLY_M6` independent tier & M6 pool isolation, `-8%/-20%` full-rent term discounts, and spec-level `/api/public/availability`) to SG2 before or together with pushing this storefront to `main`.

## Acceptance before and after a push

Verify with headless Chrome (Playwright) at 1440, 1024, 390, and 360 px in Chinese and English, Light and Dark: zero horizontal scroll and zero console/page errors; `T.zh` and `T.en` share identical keys; switching region (`sg` / `us`), currency (`usd` / `cny`), cycle (`m` / `q` / `y`), category (`personal` / `team` / `mac`), workbench scene (`claude` / `ssh` / `desktop`), high-spec variant selector, and the Ban-Replacement Cover toggle updates rendered prices, spec cards, and Console checkout URLs (`region`, `plan`, `cycle`, `ins`, `qty`, `lang`); `/terms/`, `/privacy/`, and `/refund/` reflect `$0` deposit and current cover rules. After pushing `main`, wait for GitHub Pages (`gh api repos/Jaaay50/cloudborne-mac-mini/pages/builds/latest`) and confirm live `https://mac.cloudborne.cn/` is byte-identical to local `index.html`.
