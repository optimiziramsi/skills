# session — changelog

Versions of the `session@optimiziramsi` plugin. History before the split into one plugin per concern
(the single `optimiziramsi-skills` plugin, ≤ 0.0.13) is in the
[marketplace CHANGELOG](https://github.com/optimiziramsi/skills/blob/main/CHANGELOG.md).

## 0.3.2 — 2026-12-05

- Tests only: the Stop note is checked to name no `continue` command at all.

## 0.3.1 — 2026-11-15

- In a desktop-app worktree chat the project dir is the main checkout and only the cwd is the worktree. The session-start state line now reports the worktree's branch and uncommitted count there, and the Stop notes stay silent as they were meant to in a worktree.
- The Stop note shows the `.todo` count only when it changed since it was last noted for this repo (first sighting included), as `… (was N)` — no longer once in every new chat.

## 0.3.0 — 2026-11-13

- `/session-summary` renamed to `/session:summary`, so typing the plugin name in the `/` menu no longer also matches a skill with the same start.
- The Stop note names the audit as `/instructions:audit` (renamed in the `instructions` plugin).

## 0.2.0 — 2026-11-12

- Session start injects the state line only (plus the missing-`python3` warning). The handoff
  age, `.todo` count and instructions-audit age moved to a Stop note for the user — not model
  context, never blocking, each fact once per session, worded as facts.
- The Stop notes are silent in a linked git worktree; `NUDGES_IN_WORKTREE=1` shows them there.

## 0.1.1 — 2026-11-02

- handoff: the "Active milestones / plans" section is a record list (one dash per item), never a
  table — matching the `no-tables` convention a project's own `.agent/` lint enforces.

## 0.1.0 — 2026-10-18

- Split out of the single `optimiziramsi-skills` plugin (its `session` topic). Enable it per project with `claude plugin install session@optimiziramsi --scope project`.
