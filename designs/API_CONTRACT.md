# Gaushala — Exact API, Payload, RBAC & Validation Contract

> [!IMPORTANT]
> **DO NOT TAKE THIS CONTRACT 1:1 FOR GRANTED.**
> This document is a **point-in-time reverse-engineered snapshot** derived from reading the deployed staging frontend JS (`web/app.js`, `login.html`, `register.html`, `admin/app.js`, `super/app.js`) — **not** the authoritative backend source code or OpenAPI schema.
> Before wiring any call, the implementing agent **must verify every endpoint, HTTP method, query param, JSON field name, nullability, validation limit, status code, and RBAC rule against the actual backend repository / OpenAPI spec / live API responses.** Treat every `[EXISTS]`, `[CLIENT-DERIVED]`, and `[NEEDS BACKEND]` tag here as a starting hypothesis to confirm, never as ground truth.

**Auth transport:** Same-origin session cookie (`credentials: 'same-origin'`). *(Verify against backend security config — e.g., CSRF tokens, CORS, cookie `SameSite`.)*
**Unauthenticated response:** HTTP `401` redirects browser to `/login.html`.
**Forbidden response:** HTTP `403` on `/super/` returns Spring Security `403`; on `/api/admin/*` returns JSON `{ "error": "..." }`.

Tag legend: **`[EXISTS]`** = observed in staging JS (still verify in backend source) · **`[CLIENT-DERIVED]`** = frontend computation over observed payloads · **`[NEEDS BACKEND]`** = proposed redesign feature with no observed endpoint yet.

---

## 1. Public & Auth Endpoints

| Tag | Method | Path | Content-Type / Auth | Request Payload / Query | Response Shape (used by UI) |
|---|---|---|---|---|---|
| `[EXISTS]` | `GET` | `/api/summary` | Public | — | `{ gaushalas, cows, products, adoptions, orders, donations, wallet }` |
| `[EXISTS]` | `GET` | `/api/gaushalas` | Public | — | `[{ id, name, city, state, description }]` |
| `[EXISTS]` | `GET` | `/api/cows` | Public | — | `[{ id, gaushalaId, name, breed, ageYears, status: "available" \| "adopted", healthSummary, feedingNotes }]` |
| `[EXISTS]` | `GET` | `/api/products` | Public | — | `[{ id, gaushalaId, categoryId, name, description, unit, priceInr, monthlyAvailable, paymentModes }]` |
| `[EXISTS]` | `GET` | `/api/categories` | Auth/Public | — | `[{ id, name }]` |
| `[EXISTS]` | `GET` | `/api/tenant/status` | Public | — | `{ resolved: boolean, active: boolean, name?, slug?, publicUrlHint?, message? }` |
| `[EXISTS]` | `POST` | `/api/register` | Public JSON | `{ organizationName, contactName, phone, email, gaushalaName, slug, city, state, description, existingOrganizationId: null }` | `200 { message, slug, publicUrlHint }` · Error `{ error \| message }` |
| `[EXISTS]` | `POST` | `/login` | Public `application/x-www-form-urlencoded` | `username`, `password` (headers: `Accept: application/json`, `X-Requested-With: XMLHttpRequest`) | `200 OK` (sets cookie; then call `GET /api/auth/me` and redirect `me.canSuperAdmin ? '/super/' : '/admin/'`) · Error `401` |
| `[EXISTS]` | `POST` | `/logout` | Session | — | Clears session cookie; redirect to `/login.html?logout`. *(Bug in old `/super/app.js`: skipped this POST — redesign MUST call it on both `/admin/` AND `/super/`!)* |
| `[EXISTS]` | `GET` | `/api/auth/me` | Session | — | `{ username, displayName, role: "VIEWER" \| "OPERATOR" \| "ADMIN" \| "SUPER_ADMIN", authorities: string[], gaushalaId: number \| null, organizationId: number \| null, canWrite: boolean, canDelete: boolean, canExport: boolean, canManageUsers: boolean, canSuperAdmin: boolean }` |
| `[EXISTS]` | `GET` | `/download/gaushala.apk` | Public | — | Binary APK download |

---

## 2. Operator Desk Endpoints (`/admin/`)

### Read / List Endpoints (`GET`, Session)

| Tag | Path | Query Params | Response Fields Used by UI |
|---|---|---|---|
| `[EXISTS]` | `/api/donations` | — | `[{ id, receiptNo, donorName, phone, amountInr, channel: "CASH"\|"BANK"\|"ONLINE", mode, cashBatchId, smsSent: boolean, createdOn }]` |
| `[EXISTS]` | `/api/orders` | — | `[{ id, productId, product?: { name }, customerName, quantity, totalInr, channel, slipMonth, status, createdOn }]` |
| `[EXISTS]` | `/api/adoptions` | — | `[{ id, cowId, cow?: { name }, userName, phone, monthlyAmount, periodDays, startedOn }]` |
| `[EXISTS]` | `/api/admin/cash-batches` | — | `[{ id, batchDate, totalInr, createdBy, note }]` |
| `[EXISTS]` | `/api/admin/kind-donations` | — | `[{ id, gaushalaId, donorName, phone, itemName, estimatedValueInr, note, receivedOn }]` |
| `[EXISTS]` | `/api/admin/sponsor-expenses` | — | `[{ id, adoptionId, cowId, amountInr, expenseDate, description }]` |
| `[EXISTS]` | `/api/admin/sms-logs` | — | `[{ id, createdAt, phone, purpose, relatedId, message }]` |
| `[EXISTS]` | `/api/admin/reports/summary` | `?from=YYYY-MM-DD&to=YYYY-MM-DD` (both optional) | `{ from, to, donationsTotalInr, donationsCashInr, donationsBankInr, donationsOnlineInr, expensesTotalInr, dayExpensesTotalInr, labourPayrollTotalInr, allExpensesTotalInr, salesTotalInr, kindDonationsValueInr, netCashFlowInr }` |
| `[EXISTS]` | `/api/admin/expense-categories` | — | `[{ id, name, colorHex, requiresLabourer?: boolean }]` |
| `[EXISTS]` | `/api/admin/day-expenses` | `?categoryId={id}` (optional; omit for `All`) | `{ totalInr, rows: [{ id, categoryId, labourerId, labourerName, expenseDate, voucher, item, quantity, amountInr, note }] }` |
| `[EXISTS]` | `/api/admin/labourers` | — | `[{ id, name, phone, payType: "DAILY_WAGE"\|"CONTRACTUAL", dailyWageInr, contractAmountInr, joiningDate, exitDate, active: boolean, note }]` |
| `[EXISTS]` | `/api/admin/labourers/{id}/attendance` | — | `[{ id, labourerId, workDate, timeIn, timeOut, present: boolean, wageInr, note }]` |
| `[EXISTS]` | `/api/admin/audit` | — | `[{ id, createdAt, actor, action, entityType, entityId, detail }]` *(Note: live staging returned HTTP `200` for `VIEWER` — verify RBAC intent with backend team!)* |
| `[EXISTS]` | `/api/admin/users` | — *(call only if `canManageUsers`)* | `[{ username, displayName, role, enabled: boolean }]` |
| `[EXISTS]` | `/api/admin/data/export` | — | Binary `.xlsx` blob (`gaushala-catalog.xlsx`). **Side effect:** logs an `EXPORT workbook` row in Audit log. |

### Mutation Endpoints (`POST` / `PUT` / `DELETE`, Session)

> **Never fire mutations without checking `canWrite` / `canDelete` / `canManageUsers`!**

| Tag | Method | Path | JSON / FormData Body (exact field names) | Required | Gated By |
|---|---|---|---|---|---|
| `[EXISTS]` | `POST` | `/api/admin/gaushalas` | `{ name, city, state, description }` | all 4 | `canWrite` |
| `[EXISTS]` | `PUT` | `/api/admin/gaushalas/{id}` | `{ name, city, state, description }` | all 4 | `canWrite` |
| `[EXISTS]` | `DELETE` | `/api/admin/gaushalas/{id}` | — | — | `canDelete` |
| `[EXISTS]` | `POST` | `/api/admin/cows` | `{ gaushalaId: number, name, breed, ageYears: number (>=0), status: "available"\|"adopted", healthSummary, feedingNotes }` | all except `status` default | `canWrite` |
| `[EXISTS]` | `PUT` | `/api/admin/cows/{id}` | same as POST | same | `canWrite` |
| `[EXISTS]` | `DELETE` | `/api/admin/cows/{id}` | — | — | `canDelete` |
| `[EXISTS]` | `POST` | `/api/admin/cows/{cowId}/updates` | `{ category: "health"\|"feeding"\|"activity"\|"other", title, body }` | `cowId`, `title`, `body` | `canWrite` |
| `[EXISTS]` | `POST` | `/api/admin/categories` | `{ name }` | `name` | `canWrite` |
| `[EXISTS]` | `PUT` | `/api/admin/categories/{id}` | `{ name }` | `name` | `canWrite` |
| `[EXISTS]` | `DELETE` | `/api/admin/categories/{id}` | — | — | `canDelete` |
| `[EXISTS]` | `POST` | `/api/admin/products` | `{ gaushalaId: number, categoryId: number, name, description, unit, priceInr: number (>=1), monthlyAvailable: number (>=0), paymentModes: string }` | all except `paymentModes` (default `"advance,after_receipt"`) | `canWrite` |
| `[EXISTS]` | `PUT` | `/api/admin/products/{id}` | same as POST | same | `canWrite` |
| `[EXISTS]` | `DELETE` | `/api/admin/products/{id}` | — | — | `canDelete` |
| `[EXISTS]` | `POST` | `/api/admin/cash-batches/close` | `{ batchDate: string \| null, note: string }` | none | `canWrite` |
| `[EXISTS]` | `POST` | `/api/admin/kind-donations` | `{ gaushalaId: number, donorName, phone, itemName, estimatedValueInr: number (>=1), note, receivedOn? }` | `gaushalaId`, `donorName`, `itemName`, `estimatedValueInr` | `canWrite` |
| `[EXISTS]` | `PUT` | `/api/admin/orders/{id}/slip` | `{ slipMonth: string \| null, slipNote: string, deliveryAddress: string \| null }` | `orderId` | `canWrite` |
| `[EXISTS]` | `POST` | `/api/admin/expense-categories` | `{ name, colorHex }` (default `"#c9b6e4"`) | `name` | `canWrite` |
| `[EXISTS]` | `POST` | `/api/admin/day-expenses` | `{ categoryId: number, labourerId: number \| null, expenseDate, voucher, item, quantity: number (>=1), amountInr: number (>=1), note }` | `categoryId`, `expenseDate`, `amountInr`, plus `labourerId` if `requiresLabourer` or `name.toLowerCase() === 'labour cash'` | `canWrite` |
| `[EXISTS]` | `DELETE` | `/api/admin/day-expenses/{id}` | — | — | `canDelete` |
| `[EXISTS]` | `POST` | `/api/admin/labourers` | `{ name, phone, payType: "DAILY_WAGE"\|"CONTRACTUAL", dailyWageInr: number \| null, contractAmountInr: number \| null, joiningDate: string \| null, exitDate: string \| null, active: boolean, note }` | `name`, `joiningDate` | `canWrite` |
| `[EXISTS]` | `PUT` | `/api/admin/labourers/{id}` | same as POST | same | `canWrite` |
| `[EXISTS]` | `DELETE` | `/api/admin/labourers/{id}` | — *(409 if Labour cash expenses reference this worker)* | — | `canDelete` |
| `[EXISTS]` | `POST` | `/api/admin/labour-attendance` | `{ labourerId: number, workDate, timeIn: string \| null, timeOut: string \| null, present: boolean, wageInr: number \| null, note }` | `labourerId`, `workDate` | `canWrite` |
| `[EXISTS]` | `PUT` | `/api/admin/labour-attendance/{id}` | same as POST | same | `canWrite` |
| `[EXISTS]` | `DELETE` | `/api/admin/labour-attendance/{id}` | — | — | `canDelete` |
| `[EXISTS]` | `POST` | `/api/admin/sponsor-expenses` | `{ adoptionId: number, amountInr: number (>=1), description, expenseDate: string \| null, linkHealthCheckup: boolean }` | `adoptionId`, `amountInr`, `description` | `canWrite` |
| `[EXISTS]` | `POST` | `/api/admin/data/import` | `FormData` with `file` (`.xlsx,.xls`) | `file` | `canWrite` (`200 { created: number, updated: number, errors: string[] }`) |
| `[EXISTS]` | `POST` | `/api/admin/users` | `{ username (min 3), displayName, password (min 8), role: "OPERATOR"\|"VIEWER"\|"ADMIN" }` | all 4 | `canManageUsers` |

---

## 3. Platform Super Admin Endpoints (`/super/`)

> Every endpoint requires `ROLE_SUPER_ADMIN` (`me.role === 'SUPER_ADMIN'`).

| Tag | Method | Path | Body | Response |
|---|---|---|---|---|
| `[EXISTS]` | `GET` | `/api/super/me` | — | `{ username, displayName, role: "SUPER_ADMIN", ... }` (`401`→`/login.html`, `403`→Access Denied) |
| `[EXISTS]` | `GET` | `/api/super/organizations` | — | `[{ id, name, contactName, phone, email }]` |
| `[EXISTS]` | `POST` | `/api/super/organizations` | `{ name (req), contactName, phone, email, note }` | `200` created org |
| `[EXISTS]` | `GET` | `/api/super/gaushalas` | — | `[{ id, organizationId, name, slug, publicUrlHint, city, state, description, subscriptionStatus, startsOn, endsOn }]` |
| `[EXISTS]` | `POST` | `/api/super/gaushalas` | `{ organizationId: number, name, slug: string \| null, city, state, description }` (`description` defaults to `"—"`) | `200` created tenant |
| `[EXISTS]` | `GET` | `/api/super/subscriptions` | — | `[{ id, gaushalaId, status, planCode, startsOn, endsOn, activatedBy }]` |
| `[EXISTS]` | `POST` | `/api/super/subscriptions` | `{ gaushalaId: number, startsOn: "YYYY-MM-DD", endsOn: "YYYY-MM-DD", planCode (default "STANDARD"), note }` | `200` active subscription |
| `[EXISTS]` | `POST` | `/api/super/gaushalas/{id}/provision-admin` | `{ username, displayName: string \| null, password: string \| null (blank=generate) }` | `200 { username, password, message, slug }` *(shown ONCE in `.cred-box`!)* |

---

## 4. Exact RBAC Visibility Matrix

| Surface / Action | `Public` | `VIEWER` | `OPERATOR` | `ADMIN` | `SUPER_ADMIN` |
|---|---|---|---|---|---|
| `/web/`, `/login.html`, `/register.html` | Yes | Yes | Yes | Yes | Yes |
| `/admin/` Read 16 tabs (`Overview`..`Audit log`*) | No | Yes | Yes | Yes | Yes |
| `/admin/` Create/Edit forms & `Import Excel` (`canWrite`) | No | **Hidden** | Yes | Yes | Yes |
| `/admin/` `Delete` buttons (`canDelete`) | No | **Hidden** | **Hidden** | Yes | Yes |
| `/admin/` `Export Excel` (`canExport`) | No | Yes | Yes | Yes | Yes |
| `/admin/` `Users` tab (`canManageUsers`) | No | **Hidden** | **Hidden** | Yes | Yes |
| `/super/` Platform Console (`canSuperAdmin`) | No | `403` | `403` | `403` | Yes |
| `Tenant Desk ↔ Platform Console` switcher | No | **Hidden** | **Hidden** | **Hidden** | **Yes (both ways!)** |

*\*Note: Live staging returns HTTP `200` on `/api/admin/audit` for `VIEWER`. Frontend catches errors cleanly (`try/catch`), returning `[]` if backend tightens it to `403`.*

---

## 5. Redesign Feature Tagging (`EXISTS` vs `CLIENT-DERIVED` vs `NEEDS BACKEND`)

| Redesigned Feature (shown in Stitch) | Tag | How to Implement Without Breaking Live Backend |
|---|---|---|
| Single-row header, mobile drawer, bottom quick-bar | `[CLIENT-DERIVED]` | Pure UI layout over existing 17 views. |
| `table` → mobile stacked cards (`<768px`) | `[CLIENT-DERIVED]` | CSS/responsive rendering of existing arrays. |
| `tabular-nums`, `en-IN` `-₹42,500.75`, `—` for null/NaN, `Intl.PluralRules` | `[CLIENT-DERIVED]` | Pure frontend formatter helpers. |
| Luminance-safe `#FFFFFF`/`#122220` text on dynamic `colorHex` chips | `[CLIENT-DERIVED]` | Compute relative luminance of `c.colorHex`. |
| Inline 2-step `Delete` → `Confirm delete \| Cancel` | `[CLIENT-DERIVED]` | Replaces `window.confirm()`, calls same `DELETE` API. |
| Fixed bottom-right toast overlay, loading skeletons, branded `403` | `[CLIENT-DERIVED]` | Pure UI/CSS; replace Spring Whitelabel `403` error template on backend too if possible. |
| `Unbatched CASH donations` alert total | `[CLIENT-DERIVED]` | Filter `/api/donations` where `channel === 'CASH' && !cashBatchId`. |
| `EXPIRING (<=14d)` tenant badge | `[CLIENT-DERIVED]` | Compare `endsOn` against today when `subscriptionStatus === 'ACTIVE'`. |
| `50 rows/page` Audit Log / Donations / Orders pagination + client search/filter | `[CLIENT-DERIVED]` (MVP) / `[NEEDS BACKEND]` (scale) | Paginate/filter fetched array in client immediately; add `?page=&size=&q=` server-side when rows > 2,000. |
| `Order` select dropdown inside `Update order slip` | `[CLIENT-DERIVED]` | Populate from `state.orders` instead of raw numeric `<input>`. |
| `Structured Row-Level Import Report` (`Row # \| Sheet \| Column \| Value \| Reason`) | `[CLIENT-DERIVED]` (parse) / `[NEEDS BACKEND]` (typed) | Parse existing `res.errors: string[]` gracefully, fallback to raw string if pattern unknown; upgrade API later. |
| `Donations vs Expenses 30-day` / `Inflow vs Outflow` / `Channel Breakdown` charts | `[CLIENT-DERIVED]` | Aggregate `donations` by date/channel and `day-expenses`/`sponsor-expenses` by date; omit chart bars if date window lacks granular rows (use `reports/summary` totals for Channel Breakdown!). |
| `Cow Detail` profile + Care Updates timeline | `[NEEDS BACKEND]` | Needs `GET /api/cows/{id}/updates` (public read) to show real operator care logs; initially show `healthSummary` + `feedingNotes`. |
| `Public Sponsor a Cow` / `Order Product` submission forms | `[NEEDS BACKEND]` | Public staging catalog currently has **no** public `POST /api/donations` / `/api/adoptions` / `/api/orders` write form wired in `/web/app.js` — verify backend public endpoints before enabling submit (or treat as enquiry CTA!). |
| `Gaushala` & `Cow` & `Product` photo uploads | `[NEEDS BACKEND]` | Live entities have no `imageUrl` field yet — render crisp placeholder / fallback category icon until image upload URLs are added. |
| `Export PDF/CSV` button (seen in `desk-reports-desktop.png`) | `[NEEDS BACKEND]` | **Do NOT wire fake button!** Only `.xlsx` catalog export (`/api/admin/data/export`) exists today; either omit PDF/CSV or trigger browser `window.print()` / client CSV export from `state.report`. |
| `Delete` organization (seen in `super-orgs-subs-desktop.png`) | `[NEEDS BACKEND]` | Live `/api/super/organizations` has only `GET` and `POST`. **Hide `Delete` button until backend adds `DELETE`.** |
| Server-side `POST /logout` on `/super/` | `[EXISTS]` | Endpoint already exists; `/super/` just forgot to call it! |
