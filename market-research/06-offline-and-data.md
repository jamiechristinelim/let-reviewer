# 06 — Offline-First & Data Durability

_Last reviewed: 2026-08-18_

Context: PH learners study on phones, on mobile data, often on a commute. Offline is a feature,
not a fallback. Service workers are universally supported across Chrome, Edge, Firefox and Safari
as of 2026 — there's no platform excuse left.

## 1. Storage layers, and what belongs in each
| Layer | Use for | Notes |
|---|---|---|
| **Cache API** (via service worker) | App shell: HTML, CSS, JS, fonts, icons, `questions.js` | Precache on install; stale-while-revalidate for updates |
| **IndexedDB** | Structured, growing data: attempt log, per-item stats, scheduling queue, bookmarks | The only store usable from background sync and push handlers; `idb` or `dexie` make it tolerable |
| **localStorage** | Small, synchronous settings: user profile, current screen, feature flags | Synchronous and ~5MB-capped; fine for a profile blob, wrong for an attempt log |

Our `public/store.js` is localStorage today. That's the right call *now* — the migration trigger is
when we start logging every response (attempt history × items × sessions), which is IndexedDB-shaped.

## 2. Patterns worth adopting
- **Offline-first read path:** read from local storage always; the network only refreshes it.
- **Queue-then-sync:** writes land in IndexedDB first; Background Sync is the optimization, not the
  requirement — a plain "flush on next load" loop is enough.
- **Versioned schema + migration function.** State that survives reloads will outlive its shape.
  A `schemaVersion` field and a migration switch costs 20 lines and saves a data wipe later.
- **Never trust the cache for correctness of the bank.** Ship a `bankVersion`; when it changes,
  invalidate cached questions but *keep* the attempt log (key stats by stable question `id`).

## 3. Reported payoff
Offline-first implementations report ~95% faster repeat loads, full data persistence through
offline periods, and materially higher engagement on poor connectivity — the exact profile of our users.

## 4. Privacy / trust posture
Local-only storage is a genuine selling point: no account, no data collection, works on airplane mode.
If we ever add sync, keep local-only as the default and make the account optional and exportable
(a "download my progress as JSON" button is cheap insurance and builds trust).

## 5. Concrete gaps in this repo today
- No service worker at all — the PWA is installable but not offline-capable. **This is the single
  biggest gap between us and a "real" reviewer app.**
- Attempt history lives in the same localStorage blob as everything else; it will outgrow the
  ~5MB cap and the synchronous write cost long before the bank does. IndexedDB is the next step.
- No export/import of progress (`Store` has `version` + `migrate()` already — good; add a JSON dump).

## Sources
- [Building Offline-First PWAs: Service Workers and IndexedDB — Veduis](https://veduis.com/blog/building-offline-first-pwas-service-workers-indexeddb/)
- [Progressive Web Apps 2026: Complete Development Guide — Digital Applied](https://www.digitalapplied.com/blog/progressive-web-apps-2026-complete-development-guide)
- [offline-first — curated resources (GitHub)](https://github.com/pazguille/offline-first)
- [Frontend System Design: Offline Support and PWAs — DEV](https://dev.to/zeeshanali0704/frontend-system-design-offline-support-and-progressive-web-apps-pwas-4k8m)
