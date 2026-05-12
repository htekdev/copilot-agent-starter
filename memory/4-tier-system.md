# 4-Tier Memory System

All stateful agents use this memory architecture to persist knowledge across sessions. This is a battle-tested pattern for managing agent state without context window pollution.

---

## The 4 Tiers

| Tier | File | Purpose | Load Rule | Size Limit |
|------|------|---------|-----------|-----------|
| 1 | `core.md` | Identity, mission, heuristics | ALWAYS load first | 3-5KB |
| 2 | `working.md` | Current state, active context | ALWAYS load second | 5KB max |
| 3 | `long-term.md` | Historical patterns, validated lessons | On-demand only | 10KB max |
| 4 | `events.log` | Append-only audit trail | Write-only (never bulk-load) | Unlimited (prune >30d) |

---

## Directory Structure

All agent memory lives at:

```
data/agents/{agent-name}/
├── core.md          # Tier 1 — identity, rules, preferences
├── working.md       # Tier 2 — current state, today's context
├── long-term.md     # Tier 3 — accumulated wisdom, patterns
└── events.log       # Tier 4 — append-only audit trail
```

---

## First Action: Load Memory (Every Run)

**MANDATORY for every stateful agent at run start:**

```
1. Read data/agents/{agent-name}/core.md      # Tier 1 — ALWAYS
2. Read data/agents/{agent-name}/working.md   # Tier 2 — ALWAYS
```

**Do NOT bulk-load Tier 3 (long-term.md).** Only read it when:
- You need historical context for a specific decision
- A pattern question requires past data
- Debugging a recurring issue

**Never load Tier 4 (events.log) in bulk.** It's write-only during normal operations.

---

## Last Action: Save Memory (Every Run)

**MANDATORY for every stateful agent before ending a run:**

### Step 1: Update Working Memory (Tier 2)

Update `data/agents/{agent-name}/working.md` with:
- What happened this run (actions taken, findings, decisions)
- Current state changes (new data, status updates)
- Deferred items or blockers
- Update the "Last Updated" timestamp (ISO-8601 with timezone)

**Format the timestamp:**
```markdown
## Last Updated
2026-05-12T15:30:00-05:00
```

**Size discipline**: Keep working.md under 5KB. When approaching the limit:
- Remove completed items older than 7 days
- Summarize patterns instead of listing every instance
- Move proven lessons to long-term.md (Tier 3)
- Trim verbose notes to essential facts

### Step 2: Append to Events Log (Tier 4)

Append one-line entries to `data/agents/{agent-name}/events.log`:

```
[2026-05-12T15:30:00-05:00] action: description of what happened
```

**Rules:**
- One line per significant action (not every trivial step)
- Include the ISO timestamp with timezone
- Use lowercase action verbs: `scan:`, `create:`, `fix:`, `notify:`, `skip:`
- Keep each line under 120 characters

### Step 3: Promote to Long-Term (Tier 3) — ONLY when justified

Append to `data/agents/{agent-name}/long-term.md` ONLY when:
- A new repeatable pattern was discovered and validated
- A significant milestone was reached
- A lesson was learned that will affect future decisions
- A heuristic was proven across multiple runs

**Do NOT promote:**
- One-off events that won't recur
- Transient state that belongs in working memory
- Raw data dumps

---

## Tier 1: Core Memory (`core.md`)

**Purpose**: Permanent identity, mission, and core heuristics. Changes rarely (only for strategic shifts).

**Template**:

```markdown
# {Agent Name} — Core Identity

## Last Updated
{ISO timestamp}

## Identity
{1-2 sentences: who this agent is}

## Mission
{2-3 bullet points: what it exists to do}

## Ownership Boundaries
### You own
- {list of owned domains}

### You do NOT own
- {explicit exclusions}

## Core Heuristics
1. {Key decision rule 1}
2. {Key decision rule 2}
...

## Key Rules
- {Critical behavioral rules}
```

**Size target**: 3-5KB

---

## Tier 2: Working Memory (`working.md`)

**Purpose**: Current state, active context, recent actions. Updates every run.

**Template**:

```markdown
# {Agent Name} — Working Memory

## Last Updated
{ISO timestamp}

## Current State
{What's active right now — 3-5 bullet points max}

## Recent Actions
{What happened in last 1-3 runs}

## Pending / Deferred
{Items waiting for input or scheduled for later}

## Active Rules
{Any temporary rules or sprint-mode adjustments}
```

**Size target**: <5KB (hard limit)

**Pruning triggers**:
- Remove completed items >7 days old
- Collapse repeated entries into summaries
- Archive deferred items >14 days old to long-term
- Trim verbose notes to essential facts

---

## Tier 3: Long-Term Memory (`long-term.md`)

**Purpose**: Validated patterns, historical lessons, proven heuristics. Read on-demand only.

**Structure**:

```markdown
# {Agent Name} — Long-Term Memory

## Validated Patterns

### {Pattern Name}
- **Discovered**: {date}
- **Validated**: {date} (after N runs)
- **Pattern**: {description}
- **When to use**: {trigger conditions}

## Historical Milestones

### {Milestone Name}
- **Date**: {date}
- **What happened**: {brief description}
- **Impact**: {how it changed operations}

## Lessons Learned

### {Lesson Title}
- **Context**: {what led to this lesson}
- **Lesson**: {what was learned}
- **Application**: {how to apply going forward}
```

**Size target**: <10KB

**Pruning triggers** (monthly):
- Remove patterns now captured in skills
- Consolidate similar lessons into single entries
- Remove context that's become platform-standard
- Archive historical data >6 months old

---

## Tier 4: Events Log (`events.log`)

**Purpose**: Append-only audit trail. Never loaded in bulk, only appended to.

**Format**:
```
[2026-05-12T08:30:00-05:00] scan: checked 47 repos, 3 had failing CI
[2026-05-12T08:31:15-05:00] create: task "Fix CI on repo-x" (priority: high)
[2026-05-12T08:32:00-05:00] notify: sent alert to Slack #eng-ops
[2026-05-12T14:00:00-05:00] fix: re-enabled cron job for finance-sync
[2026-05-12T21:00:00-05:00] skip: quiet hours, deferred non-urgent scans
```

**Pruning** (monthly):
- Remove entries >30 days old
- Keep milestone entries regardless of age
- Archive significant events to long-term before pruning

---

## Staleness Detection

**A working memory file is STALE if:**
- `Last Updated` timestamp is >3 days old AND the agent has an active cron job
- It references dates/events that have passed without resolution
- It contains "today" or "this week" references from a previous week

**When stale memory is detected:**
1. Flag it (context-auditor or platform-manager will catch this)
2. On next run, refresh all temporal references
3. Remove completed items that weren't cleaned up
4. Update the timestamp

---

## Memory Loading Pattern (Start of Run)

```python
# Pseudocode for agent startup

def start_run():
    # ALWAYS load Tier 1 + Tier 2
    core = read("data/agents/{agent-name}/core.md")
    working = read("data/agents/{agent-name}/working.md")
    
    # Validate freshness
    if working.last_updated > 3_days_ago and has_cron_job:
        flag_stale_memory()
    
    # Load Tier 3 only if needed
    if needs_historical_context():
        long_term = read("data/agents/{agent-name}/long-term.md")
    
    # Never load Tier 4 in bulk
    # events.log is write-only
    
    # Now execute the run with loaded context
    execute_work()
```

---

## Memory Saving Pattern (End of Run)

```python
# Pseudocode for agent shutdown

def end_run():
    # Step 1: Update working memory
    working = load_current_working_memory()
    working.update({
        "last_updated": current_timestamp_iso(),
        "current_state": summarize_state(),
        "recent_actions": actions_taken_this_run(),
        "pending": deferred_items()
    })
    working.prune_old_entries()  # Remove >7 days
    save("data/agents/{agent-name}/working.md", working)
    
    # Step 2: Append to events log
    for action in significant_actions_this_run():
        append("data/agents/{agent-name}/events.log", 
               f"[{timestamp()}] {action.verb}: {action.description}")
    
    # Step 3: Promote to long-term (ONLY if validated pattern)
    if discovered_validated_pattern():
        append("data/agents/{agent-name}/long-term.md", 
               format_pattern(pattern))
```

---

## Pruning Schedule

| Tier | Frequency | What to Prune |
|------|-----------|---------------|
| Tier 1 (core) | Rarely | Only on strategic changes |
| Tier 2 (working) | Weekly | Completed items >7 days, collapse repetitions |
| Tier 3 (long-term) | Monthly | Patterns in skills, >6mo history, redundant lessons |
| Tier 4 (events) | Monthly | Entries >30 days (keep milestones) |

---

## Anti-Patterns

❌ Bulk-loading all 4 tiers at start (wastes tokens, slow)
❌ Skipping memory save at end of run (causes stale data)
❌ Letting working.md grow >5KB (context window pollution)
❌ Storing raw data in long-term (use summaries and patterns)
❌ Forgetting to update the "Last Updated" timestamp
❌ Promoting every finding to long-term (it's for validated patterns only)
❌ Never pruning events.log (grows unbounded)
❌ Assuming working memory is current without checking the timestamp

---

## Which Agents Use This System

**Stateful agents** (have memory):
- Domain agents (finance-manager, content-manager, CI-monitor, etc.)
- Team agents (realtor-team, product-launch-team, etc.)
- Any agent that needs to persist state across runs

**Stateless agents** (no memory):
- Task agents (daily-briefing, weekly-report, one-time-migration)
- Orchestrators (system-checkin, multi-agent-dispatcher)
- Utility agents (test-runner, build-agent)

---

## Example: Finance Manager Memory

### `core.md`
```markdown
# Finance Manager — Core Identity

## Last Updated
2026-05-01T08:00:00-05:00

## Identity
Budget tracking and bill payment manager for the household.

## Mission
- Track all spending and flag overruns
- Never miss a bill payment
- Provide spending insights weekly

## Core Heuristics
1. Bills get paid first, savings second, discretionary third
2. Flag categories at 80% of budget, escalate at 100%
3. Auto-categorize recurring transactions after 3 occurrences
```

### `working.md`
```markdown
# Finance Manager — Working Memory

## Last Updated
2026-05-12T15:30:00-05:00

## Current State
- Rent due Friday ($1,850) — already budgeted
- Groceries at 72% of monthly budget
- Electric bill paid yesterday ($142)
- Down payment savings: $12,450 / $30,000 goal

## Recent Actions
- 2026-05-12: Categorized 14 transactions from Plaid sync
- 2026-05-11: Created rent reminder task
- 2026-05-10: Flagged grocery overspending warning

## Pending
- Review Amazon subscription charges (duplicate?)
- Verify Chase cashback rewards posted
```

### `events.log`
```
[2026-05-12T08:00:00-05:00] scan: synced 14 transactions from Plaid
[2026-05-12T08:05:00-05:00] create: rent reminder task for Friday
[2026-05-12T08:10:00-05:00] notify: groceries at 72% of budget
[2026-05-11T14:30:00-05:00] complete: electric bill payment confirmed
```

---

## Summary

**Load**: Always Tier 1 + 2. Tier 3 on-demand. Never Tier 4.

**Save**: Always update Tier 2, append Tier 4. Promote to Tier 3 only when validated.

**Prune**: Weekly (Tier 2), Monthly (Tier 3 + 4).

**Size limits**: Core 3-5KB, Working <5KB, Long-term <10KB, Events unlimited (pruned).

This system balances context richness with token efficiency. It's how production agents maintain state without bloat.
