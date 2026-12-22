# Faraday — Claude instructions

Adaptive math-practice platform for Israeli high-school students. Hebrew, RTL,
KaTeX. React 18 + Vite + TypeScript, Convex backend, Gemini tutor ("Michael
Faraday") behind a server-side proxy.

## Behavior (every session, no reminder needed)

- **Ponytail.** Use the `ponytail` skill on every coding task. Delete before adding. Stdlib and native before deps. Shortest working diff.
- **Graphify first.** Before answering anything about this codebase, run `graphify query "<question>"`. It beats grep. `graphify update .` after every commit.
- **Verify before asserting.** Trace consumers before calling code dead — three "safe" cuts this project audited turned out load-bearing. Grep every caller first.

## Branches

`green-torch` is the preview branch. It is where work lands and gets checked
before production.

```
work → green-torch → master → prod
```

- Check out `green-torch` at session start (create from `origin/green-torch` if missing). Never commit to `master` directly.
- Merge `green-torch` → `master` only when asked. **Pushing `master` deploys Convex to prod** via `.github/workflows/ci.yml`, so that merge is a production release.
- `graphify update .` then push, after every commit.
- Preview URL for `green-torch`:
  `https://better-faraday-git-green-torch-yardenez13s-projects.vercel.app`
  It is built against the **dev** Convex deployment, not prod — the client URL
  is baked in at build time, so check the bundle rather than `.env.local`
  before pointing anything destructive at it.

### `backup/opus-prod-readiness-20260714` — leave it alone

A parked branch, 5 commits from 2026-07-14, never merged and **not to be merged
as-is**. Do not delete it: it is the only copy of the work.

It is half superseded. `.github/workflows/ci.yml` and `playwright.config.ts`
were redone on `green-torch` since, so merging replays them as conflicts. What
never landed anywhere is `src/lib/logClientError.ts` (client error sink) and the
whole `loadtest/` directory (k6 live-write load test).

It also touches `PracticeSession.tsx`, `TeacherDashboard.tsx` and `main.tsx`,
all of which have moved a long way since. Reconciling it is a manual job, not a
merge. If the observability or load-test work is wanted, cherry-pick `63b22ae`
and `4db9062` rather than merging the branch.

## Rules

1. **RTL is mandatory.** Logical properties only (`ms-`/`me-`, `ps-`/`pe-`). No hardcoded left/right.
2. **Design tokens only.** Everything comes from the CSS variables in `src/index.css` — never hardcode hex. `npm run lint` enforces this (`scripts/design-lint.mjs`). Full design language: `DESIGN.md`. The light clay/electric-green system is current; the old dark cobalt theme is retired.
3. **Don't break KaTeX.** Hebrew appears inside math blocks; handled by `strict: "ignore"`.
4. **Strict TypeScript.** No new `any`.
5. **Icons** come from the in-house `src/components/electric` family. No icon libraries.
6. **Mobile matters.** Students are on phones. Never load fonts/assets from a CDN — school networks filter them.
7. **One answer checker.** `convex/answerMatch.ts` decides every maths answer — server-authoritative,
   imported by the client only for optimistic feedback. Never write a second comparison; add cases to
   its golden set instead. Geometry justifications resolve through `convex/geometryTheorems.ts`.
8. **Focus mode.** A calm skin over the student screens for distractible students —
   `FocusModeContext.tsx` + the `[data-focus="on"]` block in `index.css` + `FocusBoard.tsx`. Anything
   new on a student screen that moves, celebrates, counts up or offers a detour gates on `!focus`
   (motion-only effects can ride the page's `reducedMotion`, which ORs focus in). See `DESIGN.md`.

## Commands

```
npm run dev      # vite dev server
npm run build    # tsc -b && vite build (this is the typecheck)
npm run lint     # eslint + design-lint
npm test         # vitest
npm run test:e2e # playwright (needs a live Convex backend + seedE2E:seed)
```

Convex: `npx convex dev` for local. **Never `npx convex dev --prod`** — it points
`.env.local` at production and local dev then writes real student data. Prod
deploys happen in CI on `master`. Deploy docs: `docs/deploy.md`. Pilot status
and open gaps: `docs/pilot-plan.md`.

## Watch out

- The question bank is machine-authored and unreviewed. Nothing adds to it on a schedule; `questionGen:generateBatch` still runs by hand, and `convex/crons.ts` says to schedule it again only behind a human review gate. Correctness review is a human job; students report bad questions via `questionReports`.
- `studentPowerMap` is an engine, not a screen — `levels.ts` and `homework.ts` read it.
- No auth yet. `studentId` is a client-supplied arg everywhere; rate limits are abuse-slowdown, not a security boundary.

<!-- convex-ai-start -->

This project uses [Convex](https://convex.dev) as its backend.

When working on Convex code, **always read
`convex/_generated/ai/guidelines.md` first** for important guidelines on
how to correctly use Convex APIs and patterns. The file contains rules that
override what you may have learned about Convex from training data.

Convex agent skills for common tasks can be installed by running
`npx convex ai-files install`.

<!-- convex-ai-end -->

## graphify

Knowledge graph at `graphify-out/`. `graphify query "<q>"` for questions,
`graphify path "<A>" "<B>"` for relationships, `graphify explain "<concept>"`
for one concept. `graphify-out/wiki/index.md` for broad navigation;
`GRAPH_REPORT.md` only for architecture review. `graphify update .` after
every commit (AST-only, no API cost).

Not on PATH? Use the full path: `& "$env:APPDATA\Python\Python314\Scripts\graphify.exe"`
(PowerShell) or `"/c/Users/yarde/AppData/Roaming/Python/Python314/Scripts/graphify.exe"` (bash).
