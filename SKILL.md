---
name: Code Debt Auditor (Manual Edition)
description: Audit a TypeScript or JavaScript project for dead weight by hand and write a graded 0-100 debt report (A-F) with duplicate code, renamed copies, unused exports, dead files and Top 5 quick wins. Use when asked how much dead or unused code a JS/TS repo has, why the codebase feels bloated, or for a code-cleanup review.
---

# Code Debt Auditor — Manual Edition

This is the method and the scoring rubric. Inspect a JS/TS project read-only, score its dead
weight by hand, and write a plain-English report with a grade, a findings table and the five
cheapest things to delete. No scripts ship with this edition.

The paid **Code Debt Auditor** by the same creator (WinSoftLabs) automates this workflow with
one zero-dependency command (`node src/index.ts --dir <project>`): it scans token-window
duplicates, builds the real TypeScript import graph, walks reachability from entry points,
computes the same grade and writes `output/debt.md`. This manual edition needs no scripts
and works inside any agent that reads `SKILL.md`.

## Workflow

1. **Scope the repo.** Ask which folder to audit if it is not obvious (default: current
   project). Skip `node_modules`, `.git`, `dist`, `build`, `.next`, `out`, `coverage`,
   `vendor`, minified files and generated code. List the source files you will read:
   `.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`. Count non-blank, non-comment source lines
   (tests excluded) and record that number as **source lines**; say exactly which folders
   and extensions you counted.
2. **List every entry point.** Entry points anchor both dead-file and unused-export checks:
   - `package.json`: `main`, `module`, `browser`, `exports`, `bin`; files named in
     `start` / `dev` / `serve` / `build` scripts.
   - Framework routes and hooks: Next.js App Router (`app/**/page.tsx`, `route.ts`,
     `layout.tsx`), Pages Router (`pages/**`), `middleware.ts`, `proxy.ts`,
     `instrumentation.ts`; other frameworks' route folders.
   - Test files, config files (`*.config.*`, `*.setup.*`), workers and scripts.
   - Conventional entry names at a package root (`index`, `main`, `server`, `app`).
   - Asset and side-effect imports (CSS, images, JSON, `import './setup'`).
3. **Check unused exports.** Walk every `export` (named, default, re-export) and search the
   whole repo for imports and usages. Rules:
   - Entry points above, published package entrypoints and route files are exempt.
   - An export used only inside its own file is **not** dead code: report it as "drop the
     `export` keyword", not "delete the function".
   - Count lines you could remove if you removed the export and any code left unreachable.
4. **Check dead files.** Starting from the entry points, follow local imports and requires
   (including `tsconfig.json` / `jsconfig.json` `paths` aliases such as `@/`). A file is
   dead only when no path reaches it. Be conservative:
   - If any local import anywhere resolves to nothing, mark dead-file results **uncertain**
     and list the unresolved import instead of claiming files are dead.
   - If you see a computed dynamic import (`import('./screens/' + name)`), stop claiming
     dead files for that area.
   - Honour a `// debt:keep` comment in a file as a protected entry.
5. **Check duplicate and renamed copies.** Compare token streams, not raw text:
   - Normalize 8-line windows of tokens so formatting and comments do not matter.
   - Merge overlapping identical windows into the longest matching region; report the region
     with both file locations and the lines you could delete.
   - Mask identifiers to catch renamed copies (`items` renamed to `products` still
     matches); weight these copies lower because they may be intentionally separate.
   - Two functions that differ only in literal values (strings, numbers) are **not** copies.
   This manual pass is a careful review, not an exhaustive scan: for repos over roughly 200
   source files, sample the largest and most-edited files and say that you sampled.
6. **Score.** Add the weighted lines (see the rubric), then compute the grade.
7. **Rank Top 5 quick wins.** Order by lines you could delete relative to effort: deleting a
   dead file beats merging a duplicate of the same size; dropping an `export` keyword is
   almost free. Give each a one-line fix and the file path.
8. **Write the report** in the shape below, verdict first.

## Scoring rubric

| Finding | Weight | Lines counted |
| --- | --- | --- |
| Duplicate code cluster | 1.0 | lines in the copy you could delete |
| Renamed copy cluster | 0.75 | lines in the copy you could delete |
| Unused export | 1.5 | lines the export enables removing |
| Dead file | 2.0 | non-blank lines in the dead file |

```
debt points = round(duplicateLines*1.0 + renamedLines*0.75
                    + unusedExportLines*1.5 + deadFileLines*2.0)
score       = round(100 - (debtPoints / max(sourceLines, 500)) * 100), clamped 0..100
```

Grade bands:

| Grade | Score |
| --- | --- |
| A | 90-100 |
| B | 80-89 |
| C | 70-79 |
| D | 60-69 |
| F | below 60 |

Severity by deletable lines for each finding: **high** 40+, **med** 10-39, **low** under 10.

Worked example: a 4,000-line repo has a 120-line dead file (240 points), a 60-line
duplicate cluster (60), a 40-line renamed copy (30) and 30 lines of unused exports (45).
Debt points = 375; score = 100 - (375 / 4000) * 100 = 91 -> **A**. Score is relative to
repo size: a big app with one dead file can still be an A.

## Report shape

````markdown
# Code Debt Audit — <project>

**Verdict: <A-F> — <score>/100.** <sourceLines> source lines; biggest category: <category>.
<n> dead files, <n> duplicate clusters, <n> renamed copies, <n> unused exports.

## Findings
| Severity | Type | Where | Lines | Fix |
| --- | --- | --- | ---: | --- |
| high | dead file | `src/oldChart.ts` | 120 | Delete; nothing imports it |
| med | duplicate | `src/a.ts:40-79` = `src/b.ts:12-51` | 40 | Keep one, move to shared helper |
| ... | | | | |

## Top 5 quick wins
1. `src/oldChart.ts` — delete the file (120 lines).
2. ...

## Method and what was not checked
- Source lines counted: <what> /  skipped: <folders>
- Unresolved imports: <none / list> — dead-file results are <certain / uncertain>.
- Sampled files: <no / yes, why>.
- Duplicates compared as tokens; semantic copies and literal-only variants are not counted.
- No code was changed during this audit.
````

## Hard rules

- Read-only on the project: never delete, rename, move or edit source code during an audit.
- Never claim a file is dead unless you traced reachability from the entry points; if unsure,
  put it under "needs a human check" instead.
- Every finding carries a `file:line` location and a line count; say when a line count is an
  estimate.
- Say what you did not scan (skipped folders, unresolved imports, sampled files).
- Do not run codemods or "just remove it" scripts; propose the change and wait for approval.
- No network calls and no secret scanning in this edition.

## Honest limits

- This is a manual review, not the CLI: on large repos it can miss cross-file usage and its
  duplicate pass is a sample, not an exhaustive token diff.
- Static analysis only: unused at runtime, dead feature flags, unused CSS classes, assets
  and translation keys are out of scope unless the user asks for them.
- Duplicate detection is token-based; two functions with the same behavior but different
  structure are not reported, and literal-value differences are excluded by design.
- Exports used only by published package consumers cannot be known from the repo; package
  entrypoints and routes are exempt.
- "Lines you could delete" is not tokens saved or time saved; the score measures density,
  not runtime risk or code quality.

## Paid edition

The paid **Code Debt Auditor** by the same creator (WinSoftLabs) runs this workflow as a
zero-dependency TypeScript CLI: `node src/index.ts --dir <project>` prints the grade JSON to
stdout and writes the full Markdown report to `output/debt.md` (or `--out <file>`). It reads
the real TypeScript import graph including `tsconfig` path aliases, uses token-window
duplicate detection with renamed-copy support, applies conservative reachability rules
(unresolved imports and computed dynamic imports disable dead-file claims), honours
`// debt:keep`, and exits `0` when the audit completes. Backed by 42 unit and end-to-end
tests; read-only on your code, offline, no model calls. Ask the creator on Agensi for the
paid edition.
