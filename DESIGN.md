---
version: alpha
name: Gaushala — Lime-Wash Courtyard & Civic Registry
description: Single-theme light-mode design system uniting a high-trust multi-Gaushala public seva/adoption/shop portal (Persuade) with a sunlit, daylight-legible multi-tenant operator desk and platform console (Operate). English only. WCAG 2.1 AA verified.
---

# Gaushala Design System

**Visual World:** Lime-Wash Courtyard & Deep Sanctuary Teal (`Persuade`: `seed:32c1de1d9420f11f`) paired with Civic Sanctuary Registry (`Operate`: `seed:9060a3885519ae45`).

- **Theme mode:** Light only (`color-scheme: light`). Physical scene: morning sunlight across cool lime-washed sanctuary courtyards, caretakers checking phones outdoors in bright daylight, and trust accountants reviewing crisp printed-grade ledgers at a desk.
- **Language:** English only (`en-IN` INR currency grouping `₹1,23,456.00`, `Intl.PluralRules` singular/plural handling, graceful Unicode rendering for user-entered Devanagari, diacritics, CJK, and RTL strings).
- **One system, two registers:** Public showcase uses bold `Bricolage Grotesque` display headlines with bespoke courtyard/cow/product photography and full-width teal bands; Operator Desk and Platform Console switch to single-family `Public Sans` on a fixed `rem` scale with `tabular-nums`, dense scannable rows, and zero ornamental motion.

## Colors

Cool lime-washed plaster grounds (`#F4F7F5` canvas, `#FFFFFF` cards, `#EAEFED` inset plaster) stay strictly calm and achromatic-mineral so color only marks structure, primary seva actions, and real operational state. Deep Sanctuary Teal (`#0E3B3E`) owns structural navigation rails and public header bands. Burnished Saffron-Ochre (`#9B5306`) is strictly reserved for the single primary action per view and active selection cues. Every pair below has been mathematically verified at **>= 5.78:1** WCAG AA contrast.

```yaml
colors:
  primary: "#0E3B3E"
  primary-hover: "#0A2C2E"
  primary-container: "#1E5B46"
  on-primary: "#FFFFFF"
  on-primary-muted: "#CBE0DC"
  accent: "#9B5306"
  accent-hover: "#7E4204"
  accent-text: "#8E4B05"
  accent-surface: "#FDF3E6"
  accent-on-surface: "#6F3A03"
  on-accent: "#FFFFFF"
  surface: "#F4F7F5"
  surface-card: "#FFFFFF"
  surface-subtle: "#EAEFED"
  surface-header-dark: "#1A3333"
  on-surface: "#122220"
  on-surface-muted: "#455956"
  border: "#CED8D3"
  border-strong: "#9FB2AA"
  status-ok: "#0F4D39"
  status-ok-bg: "#E4F3EC"
  status-warn: "#7A4700"
  status-warn-bg: "#FDF1DC"
  status-danger: "#8B1E1E"
  status-danger-solid: "#9E2222"
  status-danger-bg: "#FCEAEA"
  status-info: "#1B4965"
  status-info-bg: "#E6F0F6"
  on-danger: "#FFFFFF"
  shadow-tint: "rgba(14, 59, 62, 0.08)"
```

**Dynamic Category Chip Rule (Day Expenses POS Rail):** Never hardcode `#1A1A1A` text on custom `colorHex` backgrounds. Compute relative luminance `L` of `colorHex` at render time: use `#FFFFFF` ink when `L < 0.35`, `#122220` ink otherwise, ensuring `>= 4.5:1` contrast even on `#111111` user-created chips.

## Typography

Display (`Persuade` only): **Bricolage Grotesque** (warm geometric-humanist display face with strong architectural character; avoided generic defaults like Inter/Playfair/Fraunces/Plus Jakarta Sans/DM Sans).
UI & Body (all surfaces): **Public Sans** (crisp civic clarity, built-in tabular numerals `tnum`, sunlight-readable at `13–16px`).
Code / Data IDs only: **JetBrains Mono** (strictly for tenant slugs, receipt IDs, UUIDs, and one-time credentials — never as decorative costume).

All numeric KPIs, currency amounts (`₹`), ages, quantities, and table numeric columns enforce `font-variant-numeric: tabular-nums`. **Minimum `font-size: 16px` on all `input`, `select`, and `textarea` elements** to prevent iOS Safari auto-zoom.

```yaml
typography:
  display-hero:
    fontFamily: Bricolage Grotesque
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.06
    letterSpacing: -0.025em
  display-hero-mobile:
    fontFamily: Bricolage Grotesque
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-section:
    fontFamily: Bricolage Grotesque
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.18
    letterSpacing: -0.015em
  app-title:
    fontFamily: Public Sans
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: -0.01em
  panel-title:
    fontFamily: Public Sans
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.35
  kpi-value:
    fontFamily: Public Sans
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.015em
  body-lg:
    fontFamily: Public Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  body-md:
    fontFamily: Public Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Public Sans
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: Public Sans
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.3
  table-header:
    fontFamily: Public Sans
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0.04em
  input-text:
    fontFamily: Public Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
  code-id:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.45
```

## Spacing & Shape

Strict `4px` base grid. Generous editorial separation on Public Portal (`64–96px` section gaps, more space above headings than below); crisp operational rhythm on Desk/Console (`16–24px` panel padding, `16px` grid gutters, `12px` form stack gaps). Never mix sharp and pillow-rounded shapes arbitrarily: architectural structural radii (`6–12px`) for panels, inputs, chips, and buttons, full pill (`999px`) strictly for semantic status badges.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  3xl: 48px
  4xl: 64px
  sidebar-width: 248px
  touch-target-min: 44px
  content-max: 1280px
rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 10px
  lg: 14px
  full: 999px
```

## Layout & Responsive Architecture

- **Breakpoints:** Mobile `320–767px` (design baseline `390×844`), Tablet `768–1023px` (baseline `768×1024`), Desktop `>= 1024px` (baseline `1440×900` / `1920×1080`, tested up to `2560×1440`).
- **Grid hygiene (fixes `+577px` overflow):** Every CSS grid content track uses `minmax(0, 1fr)`; `.main`, `.content`, `.panel`, `.grid-2 > *`, `.exp-main`, and `.labour-split > *` explicitly set `min-width: 0`.
- **Table → Card list below `768px`:** Ledger tables (`Donations`, `Orders`, `Adoptions`, `Audit log`, `Tenants`, `Organizations`, `Subscriptions`, `Users`) collapse cleanly to stacked labeled cards on mobile (or horizontally scrolling inside a contained `overflow-x: auto` wrapper with `min-width: 0` parent). Zero document-level horizontal overflow.
- **Mobile Operator Shell (`< 900px`):** Replace the multi-row wrapping green button wall (which ate 100% of `844×390` landscape height!) with a **compact `56px` sticky top bar** (hamburger button + current page title + Refresh icon) opening an **off-canvas `18rem` Teal navigation drawer** grouped into 4–5 accordions (Core / Operations / People / Finance / System), **paired with a 4-item mobile bottom quick-bar** (`Expenses`, `Attendance`, `Cash Close`, `Cows`) for one-tap daily field work (hidden/compact on landscape `max-height: 450px`).
- **Public Portal IA (from `ui-research`):** Hero holds **1 primary CTA (`Sponsor a Cow`) + 1 secondary anchor (`Browse Gaushalas`)**; **Download Android APK**, **Register a Gaushala**, and **Operator Login** sit in utility/footer tiers so sticky header stays single-row `<= 64px` (`56px` mobile). Cow & Product cards use **`1:1` (`aspect-square`)** photos with 3–4 scannable fields; clicking opens full detail / Monthly-first sponsorship flow (explicit recurring notice before payment). `/register.html` keeps `<= 8` visible fields per step with one **Full Name** input.
- **Bulk Excel Import Error Report:** Render a structured table (`Row #`, `Column`, `Provided Value`, `Error Reason`) instead of concatenating errors into a plain paragraph.
- **Subscription Lifecycle Badges:** Standardize to 4 mutually exclusive states (`ACTIVE`, `EXPIRING` `<= 14d`, `EXPIRED`, `NONE`) with icon + label + tint.
- **Sticky header & anchor offsets:** Public `.site-top` stays single-row (`64px` desktop, `56px` mobile with drawer menu) and every `#gaushalas`, `#cows`, `#products` anchor target sets `scroll-margin-top: 88px`.
- **Zero-CLS rules:**
  - `scrollbar-gutter: stable;` on `html` (eliminates `15px` Windows scrollbar shift).
  - `.toast` is always `position: fixed; bottom: 24px; right: 24px;` (mobile: full-width bottom overlay with `env(safe-area-inset-bottom)`), never in-flow above `#content`.
  - `#tenantBanner` reserves layout or renders inside a fixed/bottom slot (or SSR header slot) so it never pushes `.hero` down `CLS 0.59`.
  - `.cred-box` ("Credentials shown once") renders inside a dedicated anchored confirmation panel/drawer with `overflow-wrap: anywhere` — never pushes `Tenants` table down `255px`.
  - Loading states use exact-height skeletons matching card/row `line-height`, never collapsing `#content` to empty `"…"`.
  - On `Day expenses`, switching between `All`, `Fodder`, and `Labour cash` keeps form geometry stable (place conditional `Active labourer` selector consistently or inside a reserved slot without shifting `Date`/`Amount`/`Submit`).
- **Viewport & Mobile-Native Meta Floor:**
  - `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, interactive-widget=resizes-content">`
  - `<meta name="theme-color" content="#0E3B3E">` and `<meta name="color-scheme" content="light">`
  - `-webkit-tap-highlight-color: transparent`, `-webkit-text-size-adjust: 100%`, `overscroll-behavior: none` on root / `contain` on drawers & inner scroll containers, `touch-action: manipulation` on controls, `user-select: none` on buttons/chips/tabs (never `body`).
  - `min-height: 100dvh` on app shell (`.shell`), `min-height: 100svh` on public hero; `align-content: start` on mobile grid shell so `aside` never stretches to fill viewport before data arrives.
  - All `:hover` rules wrapped inside `@media (hover: hover) and (pointer: fine)`.

## Motion

Motion conveys state only — calm, decisive, zero choreography on repeated daily operator actions.

```yaml
motion:
  press-feedback:
    duration: 120ms
    timingFunction: cubic-bezier(0.23, 1, 0.32, 1)
  state-change:
    duration: 180ms
    timingFunction: cubic-bezier(0.23, 1, 0.32, 1)
  drawer-enter:
    duration: 260ms
    timingFunction: cubic-bezier(0.32, 0.72, 0, 1)
  toast-enter:
    duration: 320ms
    timingFunction: cubic-bezier(0.23, 1, 0.32, 1)
```

- **Buttons / Chips / Nav:** `:active { transform: scale(0.97); }` (`120ms`). Never animate `width`, `height`, `margin`, `padding`, or `transition: all`.
- **Keyboard actions & table tab switches:** Instant (`0ms` transition) for `100+/day` frequency.
- **Popovers / Dropdowns:** Scale from `0.96` with `opacity: 0` using `transform-origin: var(--transform-origin)` (`160ms`).
- **Reduced motion:** Wrap non-essential transforms inside `@media (prefers-reduced-motion: no-preference)`.

## Components

```yaml
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.sm}"
    padding: 12px
    height: 44px
  button-primary-hover:
    backgroundColor: "{colors.accent-hover}"
  button-brand:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: 12px
    height: 44px
  button-brand-hover:
    backgroundColor: "{colors.primary-hover}"
  button-secondary:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: 12px
    height: 44px
  button-danger:
    backgroundColor: "{colors.status-danger-solid}"
    textColor: "{colors.on-danger}"
    rounded: "{rounded.sm}"
    padding: 10px
    height: 44px
  input-default:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.sm}"
    padding: 12px
    height: 44px
  card-surface:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: 20px
  sidebar-rail:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary-muted}"
    width: 248px
  table-header-sticky:
    backgroundColor: "{colors.surface-header-dark}"
    textColor: "{colors.on-primary}"
  panel-subtle:
    backgroundColor: "{colors.surface-subtle}"
    textColor: "{colors.on-surface-muted}"
    rounded: "{rounded.md}"
    padding: 16px
  cred-box:
    backgroundColor: "{colors.accent-surface}"
    textColor: "{colors.accent-on-surface}"
    rounded: "{rounded.md}"
    padding: 16px
  divider-hairline:
    backgroundColor: "{colors.border}"
    height: 1px
  divider-strong:
    backgroundColor: "{colors.border-strong}"
    height: 1px
  link-accent:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.accent-text}"
  elevation-overlay:
    backgroundColor: "{colors.shadow-tint}"
  badge-active:
    backgroundColor: "{colors.status-ok-bg}"
    textColor: "{colors.status-ok}"
    rounded: "{rounded.full}"
    padding: 6px
  badge-warn:
    backgroundColor: "{colors.status-warn-bg}"
    textColor: "{colors.status-warn}"
    rounded: "{rounded.full}"
    padding: 6px
  badge-danger:
    backgroundColor: "{colors.status-danger-bg}"
    textColor: "{colors.status-danger}"
    rounded: "{rounded.full}"
    padding: 6px
  badge-info:
    backgroundColor: "{colors.status-info-bg}"
    textColor: "{colors.status-info}"
    rounded: "{rounded.full}"
    padding: 6px
```

- **Buttons & Touch Targets:** Minimum `44×44px` hit area on mobile (including table Edit/Delete/Open actions and nav links). Never use `.btn.tiny` below `44px` height on touch viewports.
- **Inline 2-Step Delete Confirm:** Replace all 4 blocking `window.confirm()` calls (`gaushalas`/`cows`/`products`/`dayexp`/`labour`/`attendance`) with inline button progression: `Delete` → `[Confirm delete] [Cancel]` (zero OS modal interruption).
- **One-Time Credential Card (`.cred-box`):** Highlighted with subtle ochre dashed border on `#FDF3E6`, `JetBrains Mono` codes with `overflow-wrap: anywhere`, explicit per-field `Copy` button (`Copy → Copied!` fixed-width grid stack to avoid resizing!), and explicit dismissal control (`I have saved these credentials`).
- **Status Badges:** Always icon + word + tint (`● ACTIVE`, `◐ EXPIRING`, `✕ EXPIRED`, `— NONE`, `Read-only VIEWER`) — never color alone.
- **Focus Ring:** `:focus-visible { outline: 2px solid #0E3B3E; outline-offset: 2px; }` on light surfaces; `outline: 2px solid #CBE0DC;` on deep teal sidebar rail.
- **Icons:** Single consistent outline SVG icon library (Lucide, `1.75px` stroke, `18–20px` explicit width/height). Never use raw Unicode glyphs or emojis as UI icons.
- **Brand Mark:** Minimal geometric lime-wash courtyard arch + stylized cow horn/leaf mark in `#0E3B3E` / `#9B5306`, shipped as crisp SVG favicon (`<link rel="icon">`) eliminating `404` on `/favicon.ico`.

## Data Formatting, Escaping & Edge-Case Rules

- **Strict escaping:** Escape every user/API string in HTML templates (including tables with action buttons — never pass raw data strings into `htmlCells=true`!).
- **Currency & numbers:** Format via `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR', maximumFractionDigits: 2 })` producing `-₹42,500.75` (minus before `₹`), never `₹-42,500.75`. Non-finite / `null` / `undefined` render `—`, never `₹0`, `₹NaN`, `null`, or `"nully"`.
- **Plurals:** Use `Intl.PluralRules('en')` (`"1 gaushala"`, `"9 gaushalas"`).
- **Long text / identifiers:** `overflow-wrap: anywhere` on emails, slugs, URLs, receipt IDs, and `.cred-box code`. Clamp `/web/` card descriptions to 3 lines with full detail view on click. Set `dir="auto"` on user-generated text cells.
- **Single-item grids:** Use `repeat(auto-fill, minmax(280px, 1fr))` on `/web/` so 1 item never stretches across `1280px`.
- **Collections:** Paginate `Audit log`, `Donations`, `Orders`, `SMS log` at `50 rows/page` with search + date/role filters and result count.
- **Textareas & limits:** `field-sizing: content; max-height: 40vh;` with `maxlength` synced to backend column limits.
- **Empty & error states:** Always name the problem and recovery action (`"No active labourers — register one under Labour first."` with direct link button; branded `403 Access Denied` with `Return to Operator Desk` / `Sign out` actions).

## Do's and Don'ts

- **Do** preserve calm cool lime-wash white grounds and reserve deep teal `#0E3B3E` for structural bands/rails and ochre `#9B5306` for primary actions.
- **Do** keep `font-variant-numeric: tabular-nums` on every financial, count, age, and table numeric cell.
- **Do** design mobile `390×844` and desktop `1440×900` together, collapsing `/admin/`'s 17 nav items into a grouped drawer on `< 900px`.
- **Do** ensure every text/chip background pair clears WCAG AA `4.5:1` (`color-contrast` = `0` violations).
- **Do** keep all `Persuade` imagery clearly authentic to Indian indigenous cows and sanctuaries (and tag synthetic placeholder rasters with embedded provenance).
- **Don't** fall back to cream + thin serif + terracotta rounded cards or nested card-in-card boxes.
- **Don't** place kickers/eyebrows above headings or decorative section numbers (`01 / 02 / 03`).
- **Don't** add `transition: all`, gratuitous page-load stagger choreography, or hover-only actions on touch devices.
- **Don't** render blocking `window.confirm()`, in-flow pushing `.toast` banners, unpaginated 1,000-row tables, or fabricated tax-exemption claims (`80G`, donor testimonials).
- **Don't** skip `POST /logout` on `/super/` Sign out, or omit the `Tenant Desk ↔ Platform Console` switcher for `SUPER_ADMIN`.
