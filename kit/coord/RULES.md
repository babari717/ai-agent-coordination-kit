# RULES — coordination rules (single source of truth)

This file is the only source of truth for coordination rules. Entry files (CLAUDE.md etc.)
are just signposts to read first; project-specific work rules live in AGENTS.md, and if
they conflict, AGENTS.md wins.

## 0. Read at the start of every run
Read this RULES.md, your entry file, the progress board (PROGRESS.md), and your assigned
tasks in coord/tasks/. Rule changes take effect from the next run.

## 1. Task shape
- 1 task = 1 file (coord/tasks/) = 1 owner = 1 branch (prefixes: cc/ cx/ gm/)
- States: proposed → todo → doing → review → done (blocked when stuck)
- Anyone may propose (file as proposed). A coordinator triages and assigns.
- Max 2 tasks in "doing" per AI.
- Log decisions in the task file as: decision / rationale / impact.

## 2. Commit and push
- Commit and push per work unit. Never end a run with unpushed work.
- No force push, no automatic rebase. If histories collide, stop and record it.
- Commit only the paths you worked on. No blanket add, stash, reset, or clean.

## 3. Review and merge
- A different AI reviews than the one that implemented (cross-review).
- {{MERGE_POLICY}} (e.g. auto-merge after a passed review; direction changes, money,
  publishing, rule changes and deletions need human approval)

## 4. Things that need a human decision (never auto-proceed)
Direction changes / money (purchases, billing, funds) / publishing (visibility, posts,
releases) / important changes to these rules / deletions. Everything else that continues
the agreed direction may proceed automatically.

## 5. Safety deny-list
- Never write secrets (API keys, passwords, tokens) into the repository.
- Never delete or overwrite production data.
- No external sending (email, posts, publishing) without human approval.
- No purchases or billing that were not explicitly decided.
