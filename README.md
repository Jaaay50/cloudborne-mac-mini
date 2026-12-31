# Cloudborne Mac Cloud storefront (`mac.cloudborne.cn`)

Single static page (`index.html`, no build step, zero external assets) for renting dedicated Apple Silicon Mac mini (M4 / M4 Pro / M5 Pro / M6) and Mac Studio (M4 Max / M5 Max / M5 Ultra, up to 512GB unified memory) hosts in Singapore and the United States, plus enterprise bulk fleets and colocation.

- Chinese / English toggle (`?lang=zh|en`), USD / CNY display reference toggle (`?cur=usd|cny`, `1 USD ≈ ¥7.2` reference, console settles in USD), and Light / Dark / System theme shared with Console via `cb-mac-theme` (with View Transitions circular reveal).
- All self-service plans require **$0 deposit** and settle online via `https://console.mac.cloudborne.cn/checkout` (Stripe Card & WeChat Pay, auto-allocation upon payment).
- Pricing (`CATALOG` & `FAMILIES` in `index.html`, 29 canonical specs, USD excl. tax; quarterly −8% and yearly −20% discounts; defaults to Yearly; all managed subscription bundles retired from new sales):
  - **Dedicated Mac Instant Self-Service Pools**:
    - `mac_only` (`m4-16-256`, Standard Pool): **$129/mo** ($356/qtr, $1,238/yr; $103/mo eq. yearly)
    - `mac_only_m6` (`m6-16-256`, Dedicated M6 Pool): **$150/mo** ($414/qtr, $1,440/yr; $120/mo eq. yearly)
  - **Full Apple Silicon Bare-Metal Lineup (29 configs across Cards + Price Table + Frosted-Glass Quote Sheet)**:
    - **Mac mini M4**: `16G/256G` $129 · `16G/512G` $139 · `24G/512G` $150 · `32G/512G` $199 · `32G/1T` $229 /mo
    - **Mac mini M4 Pro**: `24G/512G` $239 · `48G/1T` $349 · `64G/2T` $449 /mo
    - **Mac mini M5 Pro**: `24G/512G` $279 · `48G/1T` $419 · `64G/2T` $549 /mo
    - **Mac mini M6**: `16G/256G` $150 · `16G/512G` $179 · `24G/256G` $179 · `24G/512G` $225 · `32G/512G` $289 · `32G/1T` $329 · `32G/2T` $399 /mo
    - **Mac Studio M4 Max**: `36G/512G` $329 · `48G/1T` $429 · `64G/1T` $499 · `128G/2T` $649 /mo
    - **Mac Studio M5 Max**: `36G/512G` $399 · `48G/1T` $529 · `64G/1T` $629 · `128G/2T` $849 /mo
    - **Mac Studio M5 Ultra**: `96G/1T` $849 · `256G/2T` $1,499 · `512G/4T` $2,999 /mo
- Live standard-pool and 29-spec ready inventory is fetched non-blockingly from `https://console.mac.cloudborne.cn/api/public/availability` (2.8s timeout, graceful fallback to `{ regions }` or static labels) and rendered across the hero cluster pill + frosted-glass popover, metric strip, SG / US region switcher, family cards (with `.has-stock` live green dots), and complete 29-spec price table.
- Highlights current connection stack (UU Remote, self-hosted Singapore RustDesk relay, on-demand zero-MITM multi-active OpenSSH jump gateway for Cursor / VS Code Remote-SSH & VNC-over-SSH) and enterprise bulk / formal invoicing / `$39/mo` bring-your-own-Mac colocation.
- Legal pages live at `/terms/`, `/privacy/`, and `/refund/` (retired legacy `/split` page removed).
- Preview: open `index.html` directly or run `python3 -m http.server` in this folder.
- Deploy: GitHub Pages from `Jaaay50/cloudborne-mac-mini` `main` root (`CNAME` → `mac.cloudborne.cn`). **Order dependency**: deploy `cloudborne-mac-console` (`v0.11.23+` with 8-spec `/api/public/availability` including `m6-32-1024`, pure Mac only `MAC_ONLY` `$129/$356/$1,238`, `MAC_ONLY_M6` `$150/$414/$1,440`, 12/42 sellable plans) to SG2 before or together with pushing this storefront to `main`.

## Acceptance before and after a push

Verify with headless Chrome (Playwright) at 1440, 1024, 390, and 360 px in Chinese and English, Light and Dark: zero horizontal scroll and zero console/page errors; `T.zh` and `T.en` share identical keys; switching region (`sg` / `us`), currency (`usd` / `cny`), cycle (`m` / `q` / `y`), workbench scene (`terminal` / `ssh` / `desktop`), and high-spec variant selector updates rendered prices, spec cards, and Console checkout URLs (`region`, `plan`, `cycle`, `qty`, `lang`); zero Claude/Anthropic or retired bundle references appear anywhere in rendered DOM; `/terms/`, `/privacy/`, and `/refund/` reflect `$0` deposit and hardware SLA + neutral legacy terms. After pushing `main`, wait for GitHub Pages (`gh api repos/Jaaay50/cloudborne-mac-mini/pages/builds/latest`) and confirm live `https://mac.cloudborne.cn/` is byte-identical to local `index.html`.
