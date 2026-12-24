# Gaushala — AI Agent Frontend Implementation Spec

> Hand an AI coding agent this file + [API_CONTRACT.md](API_CONTRACT.md) + [../DESIGN.md](../DESIGN.md) + [../PRODUCT.md](../PRODUCT.md) + `designs/tokens/` + `designs/stitch/` to rebuild the entire Gaushala frontend **without guessing or regressing any Pass 1–3 finding**.

## 1. Copy-Paste Starter Prompt for the Implementing Agent

```text
Redesign and implement the Gaushala frontend (single Light mode, English only)
against the existing Spring Boot backend API using:
  1. PRODUCT.md                 (product truth, roles, constraints)
  2. DESIGN.md                  (tokens, typography, layout, motion, WCAG AA rules)
  3. designs/API_CONTRACT.md    (EXACT live endpoints, payloads, RBAC, EXISTS vs NEEDS BACKEND)
  4. designs/tokens/            (tokens.css / tailwind-v4.css / tokens.dtcg.json)
  5. designs/stitch/*.png       (visual layout reference — NOT copy-paste raw HTML!)
  6. designs/AGENT_IMPLEMENTATION_SPEC.md (this file: errata, helpers, acceptance gate)

CRITICAL RULES:
- Never copy expired lh3.googleusercontent.com URLs or hardcoded 2025 dates from Stitch HTML.
- Never invent API endpoints, 80G tax badges, testimonials, or Delete buttons missing from API_CONTRACT.md.
- Escape every user/API string in HTML templates (fix all 5 Pass 3 htmlCells=true XSS sites).
- Meet 100% of the Pass 3 Acceptance Gate in Section 5 before claiming done.
```

## 2. Explicit Stitch Reference Errata (What NOT to Copy Literally)

Our automated scan of all downloaded `designs/stitch/*.html` files caught these exact sample-data / reference-only quirks. **Never copy them into production code:**

| Issue | Files Affected | Exact Rule for Implementation |
|---|---|---|
| **45 expiring `lh3.googleusercontent.com` URLs** | `pub-home-desktop.html` (13), `pub-home-tablet.html` (11), `pub-gaushala-detail-desktop.html` (6), `desk-cows-desktop.html` (6), `pub-product-detail-desktop.html` (4), `desk-cows-mobile.html` (4), `pub-cow-detail-desktop.html` (1) | **Never link external Stitch URLs.** Use local `designs/assets/` placeholders (or real uploaded sanctuary photos once backend adds `imageUrl`) with explicit `width`/`height` and `object-fit: cover` + fallback initials/icon on `onerror`. |
| **Hardcoded `2025` / `© 2025` dates** | 16 Stitch HTML files (`pub-*`, `desk-overview-desktop`, `desk-audit-log-*`, `desk-day-expenses-*`, `desk-finance-cash-desktop`, `desk-labour-desktop`, `super-*`) | Render `new Date().getFullYear()` in footers and live API ISO dates everywhere else. |
| **`Export PDF/CSV` button & `+ Record donation` button** | `desk-reports-desktop.png`, `desk-donations-desktop.png` | Backend only exposes `/api/admin/data/export` (`.xlsx` catalog) and has **no** `POST /api/donations` on `/admin/` yet. Do not render dead buttons; implement client-side CSV export from loaded arrays or hide `+ Record donation` until backend exposes it. |
| **`Delete` button on Organizations** | `super-orgs-subs-desktop.png` | No `DELETE /api/super/organizations/{id}` exists in live API. Hide `Delete` until backend adds it. |
| **Sample `2025` date** | `desk-dayexp-empty-labour-mobile.png` | Default Date input to today's ISO date (`new Date().toISOString().slice(0, 10)`). |
| **City filter mismatch** | `pub-home-tablet.png` (`Pune`/`Mathura`/`Junagadh`) vs `pub-home-desktop.png` (`Jaipur`/`Ahmedabad`/`Nashik`/`Vrindavan`) | Always derive city/Gaushala filter chips dynamically from `GET /api/gaushalas`. |
| **Toast overlap** | `desk-overview-tablet.png` | Anchor toast `position: fixed; bottom: calc(72px + env(safe-area-inset-bottom)); right: 16px;` above the mobile/tablet bottom quick-bar so it never covers row badges. |
| **Eyebrow label & decorative card numbers** | `sys-forbidden-403-desktop.png` (`403 · ACCESS DENIED` kicker) & `states-system-board-desktop.png` (`01..06`) | Omit decorative eyebrows/kickers and `01..06` numbering in shipping UI. |
| **No `80G` / tax claims** | Already scrubbed (`FORBIDDEN_HITS=0` in HTML) | Never introduce `80G`, `501(c)`, or donor testimonials without verified trust documentation. |

## 3. Mandatory Core Helpers (Drop-In Reference)

```js
// 1. Strict HTML escaping — apply to EVERY dynamic string before innerHTML/table cells
export const esc = (s) =>
  String(s ?? '')
    .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;').replace(/'/g, '&#39;');

// 2. Safe en-IN INR formatter — handles negatives (-₹42,500.75), null/undefined/NaN (—)
const inrFmt = new Intl.NumberFormat('en-IN', {
  style: 'currency', currency: 'INR', maximumFractionDigits: 2,
});
export const formatInr = (val) => {
  if (val === null || val === undefined || val === '') return '—';
  const n = Number(val);
  return Number.isFinite(n) ? inrFmt.format(n) : '—';
};

// 3. Safe text & plural helpers — eliminates "null", "nully", "1 gaushalas"
const pr = new Intl.PluralRules('en');
export const plural = (n, one, many) =>
  `${Number.isFinite(Number(n)) ? Number(n).toLocaleString('en-IN') : '—'} ${pr.select(Number(n)) === 'one' ? one : many}`;
export const orDash = (v) => (v === null || v === undefined || String(v).trim() === '' ? '—' : String(v));

// 4. Relative luminance ink picker for dynamic Day Expenses category colorHex chips
export function chipInk(hex) {
  const m = /^#?([0-9a-f]{6})$/i.exec(String(hex || '').trim());
  if (!m) return '#122220';
  const [r, g, b] = [0, 2, 4].map((i) => {
    const c = parseInt(m[1].slice(i, i + 2), 16) / 255;
    return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4);
  });
  const L = 0.2126 * r + 0.7152 * g + 0.0722 * b;
  return L < 0.35 ? '#FFFFFF' : '#122220';
}

// 5. Subscription lifecycle status (mutually exclusive)
export function tenantLifecycle(g, todayIso = new Date().toISOString().slice(0, 10)) {
  const st = (g.subscriptionStatus || 'NONE').toUpperCase();
  if (st === 'ACTIVE' && g.endsOn) {
    const days = Math.ceil((Date.parse(g.endsOn) - Date.parse(todayIso)) / 864e5);
    if (days < 0) return 'EXPIRED';
    if (days <= 14) return 'EXPIRING';
    return 'ACTIVE';
  }
  return ['EXPIRED', 'ACTIVE', 'EXPIRING'].includes(st) ? st : 'NONE';
}
```

## 4. Critical CSS & HTML Baseline (Copy Directly)

```html
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, interactive-widget=resizes-content" />
<meta name="color-scheme" content="light" />
<meta name="theme-color" content="#0E3B3E" />
<link rel="icon" type="image/svg+xml" href="/assets/favicon.svg" />
```

```css
html {
  scrollbar-gutter: stable;
  -webkit-tap-highlight-color: transparent;
  -webkit-text-size-adjust: 100%;
  overscroll-behavior: none;
}
/* Eliminate +577px CSS grid overflow bugs */
.shell { display: grid; grid-template-columns: 248px minmax(0, 1fr); min-height: 100dvh; }
.main, .content, .panel, .grid-2 > *, .labour-split > *, .exp-main { min-width: 0; }
@media (max-width: 900px) {
  .shell { grid-template-columns: minmax(0, 1fr); align-content: start; }
}
/* Anchor offsets for sticky header */
#gaushalas, #cows, #products { scroll-margin-top: 88px; }
/* Prevent iOS zoom + enforce 44px touch targets */
input, select, textarea { font-size: 16px; min-height: 44px; }
textarea { field-sizing: content; max-height: 40vh; }
button, a, [role="button"], .chip { touch-action: manipulation; }
button, [role="button"], .chip { user-select: none; -webkit-user-select: none; }
/* Numbers & wrapping */
.tabular, .kpi-value, .exp-total, td.num { font-variant-numeric: tabular-nums; }
.break-id, td, .cred-box code { overflow-wrap: anywhere; }
/* Gated hover + tactile press + focus ring */
@media (hover: hover) and (pointer: fine) {
  .nav-btn:hover { background: rgba(255, 255, 255, 0.08); }
}
.btn:active, .chip:active, .nav-btn:active {
  transform: scale(0.97);
  transition: transform 120ms cubic-bezier(0.23, 1, 0.32, 1);
}
:focus-visible { outline: 2px solid #0E3B3E; outline-offset: 2px; }
.side :focus-visible, .drawer :focus-visible { outline-color: #CBE0DC; }
/* Zero-CLS fixed toast overlay */
.toast { position: fixed; right: 20px; bottom: calc(20px + env(safe-area-inset-bottom, 0px)); z-index: 60; }
@media (max-width: 900px) {
  .toast { left: 16px; right: 16px; bottom: calc(76px + env(safe-area-inset-bottom, 0px)); }
}
```

## 5. Mandatory Automated Acceptance Gate (Re-Run Pass 3 Before Shipping)

Every implementing agent **must** verify all 8 checks headlessly across `1920×1080`, `1440×900`, `768×1024`, `390×844`, `320×568`, `844×390` landscape, `2560×1440`, `200%` root font-size zoom, `dir="rtl"`, and visible scrollbars (`--hide-scrollbars false`):

1. **Zero XSS:** Inject `<b style="color:#d00">RAW-HTML</b>` and `&amp; <em>escaped?</em>` into all entities — assert **`0`** injected `<b>`/`<em>` nodes inside any `<table>`, card, heading, or `.cred-box`.
2. **Zero Horizontal Document Overflow:** Assert `document.documentElement.scrollWidth <= window.innerWidth` on every route/role/breakpoint (`320px`, `390px`, `768px`, `1920px`, `2560px`, `200%` zoom).
3. **Landscape Mobile Usable (`844×390`):** Top sticky bar height `<= 56px` — main content (`<h1>` + first KPI/row) MUST be visible above the fold.
4. **CLS Target (`< 0.01` Load, `0` Post-Interaction):** Cold-load with delayed `/api/*` (`750–1200ms`) + `--hide-scrollbars false`. Fixed `.toast`, reserved/bottom `#tenantBanner`, anchored `.cred-box`, `scrollbar-gutter: stable`, exact-height skeletons, stable `#dayExpForm`.
5. **Worst-Case `break-ui` Pass:** Devanagari, Vietnamese, Polish, CJK, RTL Arabic (`dir="auto"`), ZWJ emoji, `bartholomew.fitzgerald@northwind-industries-holdings.example.com`, `1,500`-char description, `0` / `1` (`1 gaushala`) / `-42500.75` (`-₹42,500.75`) / `123456789.9` / `null` / `NaN` (`—`), `#111111` custom expense chip (`#FFFFFF` text!), `1,000`-row Audit Log paginated at `50/page`.
6. **Mobile-Native Pass:** Every `input`/`select`/`textarea` `>= 16px`, every mobile control `>= 44×44px`, `#gaushalas`/`#cows`/`#products` `headingTop >= stickyHeader.bottom` after anchor click, `viewport-fit=cover` + `interactive-widget=resizes-content`, no ungated `:hover`. (Plus manual real-device iOS Safari + Android Chrome smoke test.)
7. **Auth & RBAC Pass:** `/super/` `Sign out` sends `POST /logout` and invalidates cookie; `SUPER_ADMIN` can switch `/admin/ ↔ /super/`; `VIEWER` sees zero write/delete/users controls; `ADMIN` opening `/super/` sees branded `403` (not Spring Whitelabel); zero `window.confirm()` calls anywhere.
8. **Accessibility & Clean Console:** `axe-core` **`0` violations** across all views (`color-contrast >= 4.5:1`, `<main>` landmark, non-empty `<th>`, labels on all inputs); `impeccable detect --json` **`[]`**; `0` console errors; `0` `404` on `/favicon.ico`.
