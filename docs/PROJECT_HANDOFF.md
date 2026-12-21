# Chit Fund Analytics — project handoff

**Last updated: 21 December 2026.** Start here. The detailed financial-integrity record remains in [CHIT_FUND_ANALYTICS_HANDOFF.md](CHIT_FUND_ANALYTICS_HANDOFF.md); architecture in [ARCHITECTURE.md](ARCHITECTURE.md); calculation rules in [financial-model-spec.md](financial-model-spec.md).

Labels: **[V]** verified on the date shown, **[H]** recorded earlier, **[?]** unknown. No secrets in this file.

## 1. Summary

Authenticated personal chit-fund tracker: auction rounds, source-message ingestion with a review queue, verification states, append-only ledger with corrections, ROI gated on completion/verification, printable statements and XLSX/Markdown export. Portfolio project, **not production-ready financial software**.

| Layer | Technology |
|---|---|
| App | Next.js 16 (App Router, server actions/route handlers), React 19.2, TypeScript 5 |
| Data | Supabase Postgres 17 (`chitfund-analytics`, ap-northeast-1) with RLS, SQL functions/triggers in `supabase/migrations` |
| Auth | Supabase Auth (`@supabase/ssr`), bounded fetch for auth outages |
| Money maths | `big.js`; validation `zod`; forms `react-hook-form` |
| Export | SheetJS `xlsx` (server routes `/api/export`, `/api/chits/[id]/export`) |
| Tests | Vitest 4 + Testing Library (jsdom) |
| CI | GitHub Actions `ci.yml`: `npm ci`, tests, `tsc --noEmit`, `next build` on push/PR to `main` |
| Hosting | Vercel project `chitfund-analytics`, production branch `main` |

## 2. Current state

| Item | State |
|---|---|
| `main` / production | [`b90736b`](https://github.com/Nithish-kumar-git/chitfund-analytics/commit/b90736bc603c7757b2e85743f2b16819f3a763a8) (13 Nov) on Vercel production, Next.js 16.3.6 [V 20 Dec] |
| Database | Supabase `ACTIVE_HEALTHY` [V 21 Dec]; financial-integrity migration `20261113003504` applied 13 Nov with identical row counts/fingerprints [H] |
| Open PR | [PR #1](https://github.com/Nithish-kumar-git/chitfund-analytics/pull/1) from `audit-fixes/2026-12-16` |

### PR #1 contents (as of 21 Dec 2026)

1. `22c3ed1` Next.js 16.3.6 → 16.5.2 (fixes the critical cache-poisoning / draft-mode advisories) + non-breaking audit fixes.
2. `2dda4c4` Removes the one-off `/api/import-phase7h` WhatsApp import route.
3. `03178e0` (21 Dec) vitest 2.1.9 → 4.1.12 (removes critical `tinypool` RCE gadgets and vite/esbuild dev-server advisories); `xlsx` 0.18.5 → 0.20.3 from the official SheetJS CDN (fixes prototype pollution GHSA-4r6h-8v6p-xvw6 and ReDoS GHSA-5pgg-2g8v-p4x9; SheetJS no longer publishes to npm).
4. This handoff.

Verification on the PR branch (21 Dec, local): `npm audit` **0 vulnerabilities**; tests **502 passed / 17 skipped** (28 files); `tsc --noEmit` clean; `next build` OK; Vercel preview READY. `npm run lint` reports a pre-existing backlog (153 errors / 48 warnings) unrelated to these changes.

**Production still runs the vulnerable Next.js 16.3.6 until PR #1 is merged** (merging deploys to production, so it needs the owner).

## 3. Outstanding work

| Priority | Task |
|---|---|
| 1 | Owner: log in on the PR #1 Vercel preview, test an XLSX export, then merge PR #1. |
| 2 | Full Supabase Auth/RLS integration check against a disposable database (handoff §"Remaining blockers"). |
| 3 | Lint backlog (153 errors), mostly `any`/unused vars. |
| 4 | `playwright` is a runtime dependency; move to devDependencies if no server code uses it. |
| 5 | Enable Dependabot alerts (repo setting). |

## 4. Development

```bash
npm ci
# create .env.local with NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY (never commit)
npm run dev                  # http://localhost:3000
npm test && npx tsc --noEmit && npm run build
```

Node 22 is required (Supabase packages declare `>=22`). Database changes go through `supabase/migrations`; preflight on a disposable Postgres first and compare row counts/fingerprints before and after any production migration.

## 5. Security notes

- RLS is enabled on all owner-scoped tables; composite FKs enforce profile/chit ownership.
- Remaining advisories after PR #1: none (`npm audit`, 21 Dec).
- The `xlsx` dependency is fetched from `cdn.sheetjs.com` (pinned by integrity hash in `package-lock.json`).

## 6. Links

[PR #1](https://github.com/Nithish-kumar-git/chitfund-analytics/pull/1) · [`77936cc`](https://github.com/Nithish-kumar-git/chitfund-analytics/commit/77936ccd85f19e19193fbd06a43ec61b9f1f3a8b) integrity repair · [`b90736b`](https://github.com/Nithish-kumar-git/chitfund-analytics/commit/b90736bc603c7757b2e85743f2b16819f3a763a8) production · [MASTER_PROJECT_STATUS](https://github.com/Nithish-kumar-git/Nithish-kumar-git/blob/main/docs/MASTER_PROJECT_STATUS.md)
