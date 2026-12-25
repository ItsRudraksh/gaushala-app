# gaushala-app

UI/UX audit suite, design system, tokens, and complete end-to-end redesign deliverables (**design-only** — single Light mode, English only) for the Gaushala web platform.

## Start Here

- **Interactive Before / After Gallery:** Open [designs/gallery/index.html](designs/gallery/index.html) to browse all **47 redesigned Stitch screens** side-by-side against the **970 Pass 1–3 baseline captures**, copy verified WCAG AA hex tokens, and view bespoke editorial imagery.
- **Design System:** [DESIGN.md](DESIGN.md) (`@google/design.md lint`: `0 errors, 0 warnings`)
- **Product Truth:** [PRODUCT.md](PRODUCT.md)
- **Exact API, Payload & RBAC Contract:** [designs/API_CONTRACT.md](designs/API_CONTRACT.md) *(derived staging JS snapshot — verify against actual backend source before coding!)*
- **AI Agent Build Spec & Errata:** [designs/AGENT_IMPLEMENTATION_SPEC.md](designs/AGENT_IMPLEMENTATION_SPEC.md) *(starter prompt with non-1:1 mock/contract guardrails, core helpers, Pass 3 acceptance gate)*

> **Note for implementing agents:** All `designs/stitch/*` screens are **design references with synthetic mock data** to be recreated cleanly in code — never copy them 1:1 or hardcode sample data. Always verify `designs/API_CONTRACT.md` against the real backend source/OpenAPI schema before wiring endpoints.
- **Post-Redesign Audit & Remaining Fix Prompt:** [designs/POST_REDESIGN_FIX_PROMPT.md](designs/POST_REDESIGN_FIX_PROMPT.md) *(live staging re-audit scorecard + copy-paste AI agent prompt for the remaining P0/P1/P2 fixes)*
- **Expiring External URL Audit:** [designs/EXPIRED_LH3_AUDIT.md](designs/EXPIRED_LH3_AUDIT.md)
- **Engineering Handoff Spec:** [designs/HANDOFF.md](designs/HANDOFF.md) (full Pass 3 defect → fix matrix + backend checklist + recommended production stack)

## Structure

- `DESIGN.md` & `PRODUCT.md` — Canonical Impeccable + `@google/design.md` specifications.
- `designs/tokens/` — Exported tokens in 4 formats (`tokens.dtcg.json`, `tokens.css`, `tailwind-v4.css`, `tailwind-v3.json`).
- `designs/stitch/` — **47** Google Stitch screen renders (PNG + HTML) + `manifest.json` (`projects/1996772270591856295`):
  - **Public Portal (`Persuade`, 9):** Homepage (`desktop`, `tablet`, `mobile`), Mobile Nav Drawer Open, Cow Adoption Profile (`desktop`, `mobile`), Sanctuary Profile, Product Detail, Inactive Tenant & Empty Catalog state
  - **Auth & System States (6):** Operator Sign In (`desktop`, `mobile`), Management Registration (`desktop`, `mobile`), Branded `403 Access Denied` (`desktop`, `mobile`)
  - **Operator Desk (`Operate`, 27):** Overview (`desktop`, `tablet`, `mobile`), Open Mobile Nav Drawer, Gaushalas CRUD, Cows CRUD (`desktop`, `mobile`), Products Catalog + Categories tab, Donations Ledger, Cash Batches & Reconciliation, Kind Donations, Orders & Monthly Slips, Active Adoptions, Day Expenses POS (`desktop`, `mobile`, empty-labourer mobile), Labour & Attendance (`desktop`, `mobile`), Sponsor Expenses w/ health-checkup link, Reports & Charts, SMS Log, Excel Import/Export w/ Row-Level Error Report, Audit Log (`desktop` paginated 50/page, `mobile` stacked cards), Users & RBAC, `VIEWER` Read-Only Desk
  - **Platform Console (`Operate`, 4):** Tenants + One-Time `.cred-box` (`desktop`, `mobile`), Activate Subscription & Issue Admin forms, Organizations & Subscriptions
  - **System Reference (1):** UI States & Edge-Cases Reference Sheet
- `designs/assets/` — Bespoke synthetic editorial photography (Nano Banana + Stitch) & `favicon.svg`. *(Replace synthetic photos with real sanctuary photography before launch.)*
- `designs/gallery/` — Zero-dependency interactive Before/After review gallery (`0` axe-core WCAG violations, `0` Impeccable detector warnings).
- `docs/research/` — Live `ui-research` reports (Public Portal + Operate Desk).
- `screenshots/` — **970** headless Pass 1–3 baseline PNG captures (`desktop/` 220, `tablet/` 307, `mobile/` 412, `edge/` 31).
- `screenshots-after/` — **258** headless post-redesign audit PNG captures (`desktop/` 97, `tablet/` 55, `mobile/` 87, `edge/` 19).
- `.agent/skills/impeccable/` & `.agents/hooks.json` — [Impeccable](https://github.com/pbakaus/impeccable) (`4.13.20`).
- `.agents/skills/` & `skills-lock.json` — [emilkowalski/skills](https://github.com/emilkowalski/skills) (23) + 7 [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills).

> No credentials, passwords, API keys, or auth states are stored in this repository.
