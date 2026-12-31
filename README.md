# Code Debt Auditor — Manual Edition

[![skills.sh](https://skills.sh/b/WinSoftLabs30/code-debt-auditor-skill)](https://skills.sh/WinSoftLabs30/code-debt-auditor-skill)

Free agent skill. Point your agent at a TypeScript or JavaScript project and it grades how
much of the codebase is dead weight: duplicate code, renamed copies, unused exports and dead
files — with an A-F grade, a findings table and the Top 5 quick wins.

## Why

AI agents are great at adding code and bad at removing it. After a few months of "just add a
helper" you get the same function copied into three files, exports nothing imports, and whole
files nothing reaches. Tests stay green, so nobody notices.

This manual edition turns your agent into the auditor: the same method and scoring as the
paid CLI, done by reading the code, with no scripts to install.

## What it does

1. Scopes the repo and counts source lines (tests excluded).
2. Lists the entry points: `package.json` entrypoints and scripts, framework routes,
   middleware and instrumentation, tests and configs, side-effect and asset imports.
3. Finds unused exports and separates "drop the `export` keyword" from real dead code.
4. Walks reachability from entry points to find dead files — conservatively: unresolved
   imports or computed dynamic imports mark the result uncertain instead of guessing.
5. Compares 8-line token windows to find duplicate code and renamed copies.
6. Scores with the rubric: duplicate x1.0, renamed copy x0.75, unused export x1.5, dead
   file x2.0; `score = 100 - (debtPoints / max(sourceLines, 500)) * 100`; A 90+, B 80+, C
   70+, D 60+, F under 60.
7. Writes the report: verdict first, findings table with file:line and deletable lines, Top
   5 quick wins, and a plain list of what was not checked.

## Scoring at a glance

| Finding | Weight | Lines counted |
| --- | ---: | --- |
| Duplicate code cluster | 1.0 | lines in the duplicate you could delete |
| Renamed copy cluster | 0.75 | lines in the copy you could delete |
| Unused export | 1.5 | lines the export lets you remove |
| Dead file | 2.0 | non-blank lines in the dead file |

Severity: high 40+ lines, med 10-39, low under 10.

## Install

```
npx skills add WinSoftLabs30/code-debt-auditor-skill
```

Copy `SKILL.md` into your agent's skills folder (for example
`.opencode/skills/code-debt-auditor/` or `.claude/skills/code-debt-auditor/`), or install it
from the Agensi listing. No build step, no dependencies, any agent that reads `SKILL.md`.

## Use

Ask your agent:

- "how much dead code is in this TypeScript project?"
- "audit this repo for duplicate code and unused exports"
- "give me a code debt grade and the top 5 things I can delete"

## Manual edition vs paid edition

This is the manual method: read-only, no scripts, your agent does the scanning and scores by
hand. It is honest about being a review: large repos are sampled, and duplicate detection is
token-based.

The paid **Code Debt Auditor** by the same creator, WinSoftLabs, is the same workflow
automated as a zero-dependency CLI (`node src/index.ts --dir <project>`): real TypeScript
import graph including `tsconfig` path aliases, token-window duplicates with renamed copies,
conservative reachability rules, `// debt:keep` protection, JSON summary on stdout and a full
Markdown report in `output/debt.md`. 42 tests, read-only on your code, offline, no model
calls. Paid edition on Agensi: https://www.agensi.io/r/WINSOFTLABS30?to=/skills/ai-code-debt-auditor-grade-your-vibe-coded-code ($5, one-time).

## Honest limits

- Manual review: on big repos it can miss cross-file usage; say so when it samples.
- Static analysis only: dead feature flags, unused CSS/assets/i18n keys are out of scope.
- Two functions that behave the same but look different are not reported; literal-value
  variants are excluded by design.
- "Lines you could delete" is not tokens or time saved.

## License

MIT-0 — use it, modify it, redistribute it, no attribution needed.
