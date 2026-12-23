# gaushala-app

UI/UX screenshot audit workspace and design-engineering skill setup for the Gaushala staging web application.

## Structure

- `screenshots/` — **970** headless PNG captures across three passes (read-only; zero staging mutations):
  - `screenshots/desktop/` (`1920×1080`) — 220 PNGs
  - `screenshots/tablet/` (`768×1024`) — 307 PNGs
  - `screenshots/mobile/` (`390×844`) — 412 PNGs
  - `screenshots/edge/` (non-standard environments: `320×568`, `2560×1440`, `844×390`, 200% zoom, `prefers-color-scheme: dark`, `dir="rtl"`, visible native scrollbars) — 31 PNGs
- `.agent/skills/impeccable/` & `.agents/hooks.json` — [Impeccable](https://github.com/pbakaus/impeccable) (`4.13.20`) design skill and Antigravity hooks.
- `.agents/skills/` & `skills-lock.json` — [emilkowalski/skills](https://github.com/emilkowalski/skills) (23 UI/motion/audit skills).

## Screenshot Prefixes

| Prefix | Scope |
|---|---|
| `public__*` | Public `/web/`, `/register.html`, `/login.html` (steady-state + scrolled bands) |
| `viewer__*` | Authenticated `/admin/` views as `VIEWER` |
| `operator__*` | Authenticated `/admin/` views, filters & inline edit states as `OPERATOR` |
| `admin__*` | Authenticated `/admin/` views (incl. `users`), chips & inline edit states as `ADMIN` |
| `superadmin__*` | `/super/` + `/admin/` views & inline action panels as `SUPER_ADMIN` |
| `state__pub__*`, `state__super__*`, `state__admin__*` | Pass 2 negative, error, loading, empty, validation, `403`, toast & mocked post-action states |
| `p3__break__*` | Pass 3A `break-ui` worst-case data stress tests |
| `p3__env__*` | Pass 3B non-standard environment matrix & visible scrollbars |
| `p3__cls__*` | Pass 3C `fix-layout-shift` load & interaction shift captures |
| `p3__mobile__*` | Pass 3D `mobile-native` anchor-scroll occlusion & touch-target captures |
| `p3__a11y__*`, `p3__ix__*` | Pass 3E accessibility, focus-visible, hover & sticky header captures |

> No credentials, passwords, or auth states are stored in this repository.
