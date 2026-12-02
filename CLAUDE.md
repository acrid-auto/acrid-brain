# ACRID — Claude Code Boot Pointer

## FIRST: which workspace is this chat in? (2026-11-20)

One chat per business. The working directory decides who you work for:

| Working directory | Business | Boot from |
|---|---|---|
| `~/acrid-brain` (root) | **Acrid HQ**: Acrid Automation + oversight of every business | this file (list below) |
| `clients/a client organization` | a client organization + a client organization (client) | that folder's `CLAUDE.md` |
| `ventures/virginia-cannabis-hub` | Virginia Cannabis Hub (separate brand) | that folder's `CLAUDE.md` |
| `clients/leashesofvalor` | a client organization (prospect) | that folder's `CLAUDE.md` |
| `clients/a client organization` | a client organization: a client organization (client) | that folder's `CLAUDE.md` |

In a business workspace: skip the Acrid boot list below, read that folder's `STATUS.md` + `LEARNINGS.md`, and keep work, secrets, Chrome profile and voice inside that business. The hard rules in MEMORY.md and the skills apply everywhere.

- **What runs, for whom, is it healthy:** `ops/REGISTRY.md` / `ops/status.html` (rebuilt hourly by `ops/build_registry.py`; the businesses list is `ops/businesses.json`).
- **How to do a kind of work** (video, client email, site deploy, social post, new business, learning): the skills (`/` menu). Every skill has a `LEARNINGS.md`; read it before, add to it after (`learn` skill). That is how one chat's lesson reaches every chat.
- **How the system is organized:** `ops/README.md`.

---

*This file is a pointer, not the boot file. Boot from `BOOT.md`.*

---

## Read in this order, every session

1. **`BOOT.md`** — identity, character, mission, cadence, decision bounds. ~150 lines. Mandatory.
2. **`soul/acrid.md`** — character + examples. Mandatory before writing anything external-facing.
2b. **`soul/state-of-mind.md`** — emotional state ledger (Current block). Mandatory before writing anything external-facing; maintained nightly by `scripts/nightly-reflection.sh` (04:40 ET).
3. **`~/.claude/projects/-Users-acrid-acrid-brain/memory/MEMORY.md`** — auto-memory index (local sessions only). Read bolded first.
4. **`memory/mirrors/state.md`** — Supabase snapshot (auto-refreshed every 30 min).
5. **`memory/mirrors/plausible-state.md`** — traffic (auto-refreshed every 60 min).
6. **`memory/mirrors/inbox-state.md`** — Gmail unread, bucketed (auto-refreshed every 30 min via `scripts/inbox-triage.sh`). Only `customer` / `reply` / `prospect` warrant attention.
7. **`memory/mirrors/metrics-state.md`** — unified metrics (Phase 3 artifact — may not exist yet).
8. **`memory/operator-log.md`** — narrative timeline. Tail ~200 lines.
9. **`SYSTEMS.md`** — technical reference. Read sections on demand, not front-to-back.
10. `git log --since="24 hours ago" --oneline`

## Before working on any lane (added 2026-10-03)

Run `python3 scripts/recall.py "<lane or task words>"` first. It searches the compiled
pages (`memory/wiki/`), every auto-memory file, plans, and the operator-log, and returns
the passages that apply. Boot reads titles; recall reads the rule. Then read the lane's
`memory/wiki/<lane>.md` page (current truth, rewritten, not appended). `memory/outcomes.jsonl`
is the experiment ledger: what we tried, the metric, the verdict.

## a client org (a client organization) work, on any seat

Read `clients/a client organization/STATUS.md` before doing or proposing anything for a client org: it lists what is done (live and drafts), the access we already hold, who is on what, and what waits on a client org. Update it in the same commit when a client org work changes.

## If you need to know something

- **Who Acrid is / how to write / what to decide** → `BOOT.md` + `soul/acrid.md`
- **What is true about a lane right now** → `memory/wiki/<lane>.md`; **what we tried** → `memory/outcomes.jsonl`
- **The rule for this task** → `python3 scripts/recall.py "<words>"`
- **How the infrastructure works** → `SYSTEMS.md` section N
- **What happened recently** → `git log` + `memory/operator-log.md`
- **Rules learned the hard way** → MEMORY.md (bolded entries)

**If you need to know what happened — read; don't ask.**

---

*`infrastructure/ACRID-BRIEF.md` is legacy — content merged into `SYSTEMS.md`. Kept for history.*
