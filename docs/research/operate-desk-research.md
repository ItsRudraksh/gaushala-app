# UI Research: Surfaces B & C — Operator Desk & Multi-Tenant Super Admin Console (Operate Mode)

**Decision settled:** How should we structure navigation, POS-style daily expense entry, 1,000+ row ledgers, one-time credential issuance, subscription lifecycle badges, and non-disruptive feedback across mobile field phones (`320–390px`) and desktop workstations (`1280–1920px+`) in Light mode?

---

## 1. Recommendation

Use a **grouped collapsible sidebar on desktop (`>=1024px`) that turns into an off-canvas `Sheet` drawer (`18rem`) on mobile, paired with a 4-item mobile bottom quick-bar** (`Day expenses`, `Attendance`, `Cash batches`, `Cows`) so field operators reach daily tasks in one thumb tap while all 17 views stay accessible without crowding `844×390` landscape. Make **Day expenses** a POS-style single-screen flow: high-contrast category chips (tinted `12%` background + `4px` solid category dot, or WCAG G18 luminance-computed `#111827`/`#FFFFFF` text for `>=4.5:1`), `>=16px` numeric `inputmode="decimal"` amount entry, and conditional `Labour cash` worker mapping. Render ledgers and the 1,000-row audit log using **paginated native `<table>` (`25`/`50` rows/page, `tabular-nums`, `scrollbar-gutter: stable`) on desktop and stacked summary cards below `768px`**, replace `window.confirm()` with **inline 2-step row confirmation** (or WAI-ARIA `alertdialog` for tenant-wide actions), move toasts to a **fixed overlay (`CLS = 0`)**, and present one-time `.cred-box` credentials in a **dismissible modal/reserved slot** with `font-mono`, `select-all`, one-click copy, and explicit *"Shown once"* warning.

---

## 2. What I Found

| Finding | Who does it | How I know | For us |
| --- | --- | --- | --- |
| **Grouped collapsible sidebar + mobile off-canvas `Sheet` (`18rem`)** keeps 15–20 admin items navigable without horizontal overflow or landscape nav crowding | shadcn/ui Sidebar ([docs](https://ui.shadcn.com/docs/components/base/sidebar)) | Read in source | **Do it.** Group the 17 views into 4–5 collapsible sections inside the drawer, and pair with a 4-button mobile bottom bar for daily field tasks (`Day expenses`, `Attendance`, `Cash batches`, `Cows`). |
| **Color-coded Cash-In / Cash-Out entry + evening Cash Closing tally** separates daily mobile logging from physical drawer reconciliation | Khatabook ([site](https://khatabook.com/)) | Documented | **Do it.** Keep `Day expenses` POS-fast (`>=44×44px` chips, `>=16px` numeric keypad input, conditional `Labour cash` worker picker) and link directly to evening `Cash batches` reconciliation. |
| **Paginated native `<table>` (`aria-sort`, `tabular-nums`) + column visibility/filters** handles 1,000+ rows cleanly on desktop while WAI-ARIA warns against empty `<th>` | shadcn/ui Data Table ([docs](https://ui.shadcn.com/docs/components/base/data-table)), WAI-ARIA APG Table ([docs](https://www.w3.org/WAI/ARIA/apg/patterns/table/)) | Read in source, documented | **Do it.** Paginate Audit Log (`25`/`50` rows/page), label every `<th>`, and collapse table rows into stacked cards below `768px` to eliminate `+577px` mobile overflow. |
| **One-time secret reveal** shows the raw credential once at creation with a warning banner, `font-mono` `select-all` field, and 1-click copy, then purges it | Stripe API Keys ([docs](https://docs.stripe.com/keys)), Vercel Access Tokens ([docs](https://vercel.com/docs/accounts/access-tokens)) | Documented | **Do it.** Render `.cred-box` in a dedicated modal or fixed-height reserved container (`CLS = 0`) with explicit *"Copy now — this password will not be shown again"* copy. |
| **Mutually exclusive subscription lifecycle statuses** (`active`, `past_due`, `canceled`, `trialing`) directly gate tenant actions | Stripe Subscriptions ([docs](https://docs.stripe.com/billing/subscriptions/overview)) | Documented | **Do it.** Standardize tenant badges to `ACTIVE`, `EXPIRING` (<=14d), `EXPIRED`, `NONE` with distinct icon + text + tint so color is never the sole cue. |
| **Fixed overlay toasts (`CLS = 0`) + structured row-level bulk import error reporting** prevent layout jumps and silent `.xlsx` failures | shadcn/ui Toast / Base UI ([docs](https://ui.shadcn.com/docs/components/base/toast)), RazorpayX Bulk Report ([docs](https://razorpay.com/docs/x/bulk-payouts/report)) | Read in source, documented | **Do it.** Pin toasts to fixed viewport corner (`bottom-right` desktop, `top-center` mobile above quick-bar), and show an Excel import error table (`Row #`, `Column`, `Value`, `Error Reason`). |

---

## 3. Skip

- **Inline unpaginated 1,000-row virtual/infinite scroll on mobile:** Increases DOM/scroll-jank and makes audit-trail page-jumping harder for trustees (`VIEWER`); use explicit pagination (`Page X of Y`, `25`/`50` per page).
- **WAI-ARIA `grid` role for read-only/low-interaction ledgers:** APG explicitly notes native `<table>` is preferred unless every cell needs arrow-key composite widget navigation; using `<table>` avoids over-engineering keyboard focus traps.
- **Hover-only row action menus on mobile:** Field operators on phones cannot hover; keep primary row actions (`Edit`, `Delete` / `Slip`) visible as `>=44×44px` touch targets or inside a clear `⋮` action sheet button.
- **Unbounded dark custom hex fills on expense chips:** Even with white text, arbitrary user-picked mid-tone hexes fail `4.5:1` contrast (WCAG G18); either compute relative luminance to pick `#111827` vs `#FFFFFF` text, or render a neutral `#FFFFFF` / `12%`-tinted chip with a `10px` solid color dot.

---

## 4. Detailed Design Specs by Area

### A. Mobile Navigation Shell (17-Item Operator Desk)
- **Desktop (`>=1024px`):** Persistent collapsible sidebar (`240–260px` expanded, `scrollbar-gutter: stable` on main scroll container) with 4–5 semantic `SidebarGroup` accordions (*Daily Ops*, *Catalog & Orders*, *People & Labour*, *Finance & Audit*, *Admin*).
- **Mobile (`<1024px`, including `844×390` landscape):**
  - Top bar (`56px` height, `position: sticky`, `scroll-padding-top` matched to header height so anchor links never occlude headings): Hamburger trigger (`>=44×44px`) + current tenant badge + page title + compact user/logout menu.
  - Off-canvas `Sheet` drawer (`18rem` / `288px` width) holding all 17 views grouped in accordions.
  - **Bottom Quick-Bar (`<768px` portrait):** 4 fixed `>=44px`-tall tabs (`Expenses`, `Attendance`, `Cash Close`, `Cows`) for 1-handed field logging. Hide or compact to side rail on `844×390` landscape so vertical viewport isn't squeezed.

### B. POS-Style Quick Day-Expense Entry
- **Category Chip Grid:** 2–3 columns on mobile (`min-height: 44px`, `gap: 8px`). Use WCAG 2.1 G18 relative luminance (`L = 0.2126*R + 0.7152*G + 0.0722*B`) to guarantee `>=4.5:1` text contrast on custom category hexes—or safer yet, render light-surface chips (`#FFFFFF` / `#F8FAFC`, `1px solid` border) with a `10px` swatch dot in the category's custom hex, and solid active state with luminance-checked text.
- **Amount & Payment Input:** `font-size: >=16px` (prevents iOS auto-zoom), `inputmode="decimal"`, `₹` prefix, `tabular-nums`, and `en-IN` grouping preview. Missing/null values render as `—` (never `NaN` or `₹null`).
- **Conditional `Labour cash` Mapping:** Selecting the `Labour cash` category smoothly reveals a required **Worker** selector (`>=44px` height) and optional **Shift/Note** field directly below the chip grid—no modal hop required.

### C. Responsive Data Table → Mobile Card Pattern (1,000+ Rows)
- **Desktop (`>=768px`):** Native `<table>` with `<th>` headers (no empty `<th>`—use `<th scope="col"><span class="sr-only">Actions</span></th>`), `aria-sort` on sortable columns, right-aligned `tabular-nums` INR columns, sticky header inside a horizontal-scroll-safe container (`overflow-x: auto`), and explicit pagination footer (`Showing 1–25 of 1,042`, `Prev` / `Next`, page-size `25` / `50` / `100`).
- **Mobile (`<768px`):** Transform each row into a stacked card (`1px solid` border, `12px–16px` padding):
  - **Top row:** Primary identifier (Date / Actor / Item) left + Status badge / `₹` Amount (`tabular-nums`) right.
  - **Middle:** 2-column key-value metadata grid (Category, Worker, Payment mode).
  - **Bottom:** Explicit action buttons (`>=44×44px`) when permitted by RBAC (`OPERATOR`/`ADMIN`); hidden or read-only for `VIEWER`.

### D. One-Time `.cred-box` & Subscription Lifecycle Badges (`/super/`)
- **One-Time Credential Card (`.cred-box`):**
  - Triggered after creating a Tenant Admin or resetting credentials.
  - Rendered inside a **modal dialog (`role="dialog"`)** or a **pre-allocated fixed-height banner** (`CLS = 0`, never clipped by parent `overflow: hidden`).
  - Contents: Amber warning (*"Copy these credentials now. The password will not be shown again."*), `font-mono` `select-all` username/password fields, 1-click **Copy** button (icon swaps to checkmark + `"Copied"` for `2000ms`), and explicit **"Done, I've saved these"** dismiss button.
- **Subscription Lifecycle Badges:**
  - `ACTIVE`: Emerald tint + check/dot icon + `Active` (plus renewal date `tabular-nums`).
  - `EXPIRING`: Amber tint + clock/alert icon + `Expiring (Xd)`.
  - `EXPIRED`: Rose/red tint + x-circle icon + `Expired`.
  - `NONE`: Neutral slate tint + minus icon + `No plan`.
- **RBAC Badges & Super Admin Shell:** Include visible `SUPER_ADMIN` badge, tenant switcher, and explicit **Log out** button in `/super/` header.

### E. Non-Disruptive Feedback & Excel Import Error Table
- **Fixed Toast Overlay:** Pin `<Toaster />` with `position: fixed` (`bottom: 16px; right: 16px` on desktop; `top: 12px` on mobile) so toasts never shift `#tenantBanner` or form inputs (`CLS = 0`).
- **Inline 2-Step Delete Confirm (Replacing `window.confirm()`):**
  - Clicking `Delete` on a row/card swaps the action cell inline to `Delete?` + `Confirm` (destructive) + `Cancel` (focused by default per WAI-ARIA APG guidance for irreversible actions), or opens an accessible `role="alertdialog"` for high-impact tenant/batch deletions.
- **Structured Excel (`.xlsx`) Import Error Table:**
  - After upload, show a summary bar (`42 imported · 3 skipped`) followed by a compact, downloadable error table with columns: `Row #`, `Column`, `Provided Value`, `Error Reason` (modeled on RazorpayX Bulk Upload Report).

---

## 5. Next Step

Apply these patterns directly to the Surfaces B & C design tokens, Stitch MCP screens, and static HTML review gallery (`DESIGN.md` + `/admin/` + `/super/` comps).
