# 🗂️ Workspace Architect Steroid

**Folders as agent architecture, planned on paper first.**

Built for people designing agent workspaces and harnesses: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Workspace map** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Workspace Architect Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Files per project: Folders = 14, Files per folder = 9 → **126.00 files**
- Context load per task: Files read = 12, Tokens per file = 1800 → **21,600.00 tokens**
- Navigation depth: Total folders = 42, Branching factor = 3 → **3.40 levels**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/workspace-architect-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Workspace map board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Files per project** (files)
- **Context load per task** (tokens)
- **Navigation depth** (levels)
- **Instruction duplication** (%)
- **Onboarding time** (min)
- **Memory files growth** (KB/month)
- **Search hit rate** (%)
- **Archive share** (%)
- **Template reuse** (%)
- **Stale file share** (%)
- **Backup size** (GB)
- **Cleanup time saved** (hours)

## Honest limits

- Planning estimates only: this page calls no model and stores nothing online. Token counts, prices and speeds vary by provider and hardware — verify on the provider or your own machine before committing.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
