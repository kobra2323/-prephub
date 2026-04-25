# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

- **`artifacts/mcq-prep`** (web, React + Vite + wouter) — "MedPrep MCQ", a study app for INI-CET / NEET-PG MCQ practice. Frontend-only; persists state in `localStorage`. No backend API hooks.

## MedPrep MCQ – Question Bank Architecture

The app ships with a bundled question bank (~12 k MCQs across all 19 subjects) generated from Cerebellum / DAMS combined-tests HTML files dropped in `attached_assets/`. Each HTML file contains many `<iframe srcdoc="...">` quiz blocks with a `questions = [{...}]` JS array inside. Single-subject files (e.g. `CEREB_Anatomy_*.html`) use the filename to pick the subject; mixed files (Late Night PYQ Marathons, Champion's Batch, BTR, Grand Tests) detect subject **per test** from the test title and skip tests that mention more than one subject.

### Files

- `artifacts/mcq-prep/src/data/banks/<slug>.json` — auto-generated, one JSON file per subject (e.g. `medicine.json`, `microbiology.json`). Each entry has a stable `id` (`b-<sha1-prefix>` of the question text), `subject`, `topic`, `question`, `options[4]`, `correctIndex`, `explanation`, `source`.
- `artifacts/mcq-prep/src/data/banks/index.ts` — auto-generated; imports every subject JSON and exports `BANKS` and `ALL_BANK_MCQS`.
- `scripts/src/topicMaps.ts` — per-subject topic keyword maps used by the extractor (Anatomy, Anaesthesia, Biochemistry, Microbiology, Dermatology, ENT, Forensic Medicine, Medicine). Subjects without a map get `topic: null` (rendered as "Uncategorized").
- `scripts/src/extractAllCerebellum.ts` — offline extractor; processes every `attached_assets/CEREB_*.html` and rewrites `artifacts/mcq-prep/src/data/banks/`. Run with `pnpm --filter @workspace/scripts run extract:all`.
- `artifacts/mcq-prep/src/lib/store.ts` — the bank lives in memory; `localStorage` only stores user deltas (`medprep:userMcqs`, `medprep:deletedBankIds`, `medprep:sessions`, `medprep:stats`). A one-shot migration moves anything from the legacy `medprep:mcqs` blob into the new shape and remaps bookmark / session ids. Bump `SEED_VERSION` to re-trigger.
- `artifacts/mcq-prep/src/lib/types.ts` — `MCQ` type with optional `topic`; `TOPICS_BY_SUBJECT` defines canonical topic ordering per subject (used by `subject.tsx` for display).
- `artifacts/mcq-prep/src/lib/topicDetect.ts` + `htmlParser.ts` — used by the in-app upload flow. Same Cerebellum detection logic mirrored in the offline extractor.
- `artifacts/mcq-prep/src/pages/subject.tsx` — subject view shows "Practice by Topic" cards plus a topic dropdown in the practice config panel.

### Re-extracting after dropping new HTMLs

1. Drop new `CEREB_<Subject>_*.html` files into `attached_assets/`. For single-subject files the suffix between `CEREB_` and `_<digits>.html` must be a known key in `FILENAME_SUBJECT` inside `extractAllCerebellum.ts`; add it there if needed.
2. Run `pnpm --filter @workspace/scripts run extract:all` — this wipes and regenerates `artifacts/mcq-prep/src/data/banks/` and prints per-subject / per-topic counts.
3. Bump `SEED_VERSION` in `store.ts` if you want existing users' migration step to re-run.
4. (Optional) For better topic browsing on a newly-covered subject, add a topic map to `scripts/src/topicMaps.ts` and a canonical topic order to `TOPICS_BY_SUBJECT` in `types.ts`, then re-extract.
