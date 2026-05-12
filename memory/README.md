# Agent Memory Management

This directory contains the documentation and examples for the 4-tier memory system used by stateful agents.

---

## Quick Start

**For stateful agents** (agents that need to remember things across runs):

1. **At run start**: Load `core.md` (identity) + `working.md` (current state)
2. **During run**: Work with loaded context
3. **At run end**: Update `working.md`, append to `events.log`

**For stateless agents** (one-time tasks, procedures): No memory needed.

---

## The 4 Tiers

| Tier | File | Load? | Save? | Size | Purpose |
|------|------|-------|-------|------|---------|
| 1 | `core.md` | Always | Rarely | 3-5KB | Identity, mission, heuristics |
| 2 | `working.md` | Always | Always | <5KB | Current state, active context |
| 3 | `long-term.md` | On-demand | When validated | <10KB | Historical patterns, lessons |
| 4 | `events.log` | Never | Always | Unlimited | Append-only audit trail |

---

## Documentation

- **[4-tier-system.md](4-tier-system.md)** — Complete reference guide
  - System overview
  - Load/save patterns
  - Pruning rules
  - Templates for each tier
  - Anti-patterns

---

## Example

See `../data/agents/example-agent/` for a complete example of a finance manager agent's memory:
- `core.md` — Identity, mission, heuristics
- `working.md` — Current bills, budget status, pending items
- `long-term.md` — Validated patterns, historical milestones
- `events.log` — Chronological event stream

---

## Key Principles

1. **Always load Tier 1 + 2** — These define the agent's identity and current state
2. **Never bulk-load Tier 4** — It's write-only (append-only audit trail)
3. **Load Tier 3 on-demand** — Only when historical context is needed
4. **Update Tier 2 every run** — Keep working memory fresh
5. **Promote to Tier 3 sparingly** — Only validated, repeatable patterns

---

## When to Use Memory

### Use memory if your agent:
✅ Tracks state across runs (budget balances, task lists, deployment status)
✅ Learns patterns over time (auto-categorization, trend detection)
✅ Needs historical context for decisions (past incidents, lessons learned)
✅ Runs on a schedule (daily, weekly) and builds on prior work

### Don't use memory if your agent:
❌ Runs once (one-time migration, report generation)
❌ Is stateless by design (orchestrator, daily briefing)
❌ Operates on fresh context every time (code review, research)

---

## Memory Hygiene

**Weekly**: Prune `working.md` — remove completed items >7 days old

**Monthly**: Prune `long-term.md` and `events.log` — archive old data

**Always**: Update "Last Updated" timestamp when saving memory

---

## Further Reading

- [Domain agent template](../.github/agents/templates/domain-agent-template.agent.md) — Shows memory integration
- [Agent patterns](../patterns/README.md) — When to use stateful vs stateless agents
- [The Agentic Development Blueprint](https://htek.dev/blueprints/the-agentic-development-blueprint) — Full guide
