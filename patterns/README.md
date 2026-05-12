# Delegation Patterns Overview

This directory contains battle-tested patterns for multi-agent orchestration, delegation, and coordination. These patterns are drawn from real production systems managing complex workflows.

---

## 📋 Pattern Index

| Pattern | When to Use | Key Benefit |
|---------|-------------|-------------|
| **Orchestrator Prompt** | Coordinating multiple agents for the same purpose | Single consolidated output, graceful failure handling |
| **Sub-Agent Task Schema** | Delegating structured work to another agent | Clear contracts, verifiable completion |
| **Delegation Decision** | Deciding whether to delegate or do it yourself | Efficiency, avoiding over-delegation overhead |
| **Parallel Coordination** | Running multiple agents simultaneously | Speed, independent work completion |
| **Agent Steering vs Launch** | Deciding between steering existing agents or launching fresh | Context preservation vs clean slate |
| **Team Agent Pattern** | Goal-oriented initiatives requiring specialized sub-agents | Milestone tracking, phase-based coordination |

---

## 🎭 Pattern Summaries

### Orchestrator Prompt (`orchestrator-prompt.md`)
How to write prompts that coordinate multiple sub-agents and compile their results. Includes discovery, filtering, dispatch, collection, and compilation steps.

**Use when**: You need to gather status from multiple domain agents (check-ins, audits, reviews).

### Sub-Agent Task Schema (`sub-agent-task-schema.md`)
Structured format for delegating work to agents. Defines input contracts, output contracts, and completion signals.

**Use when**: You're delegating specific, well-defined work to another agent.

### Delegation Decision (`delegation-decision.md`)
Flowchart for deciding when to delegate vs do work yourself. Factors: task complexity, tool requirements, context needs, urgency.

**Use when**: Unsure whether a task warrants launching a sub-agent.

### Parallel Coordination (`parallel-coordination.md`)
Pattern for launching multiple agents simultaneously, handling failures gracefully, and collecting results.

**Use when**: You have independent work that can run in parallel (research, checks, analysis).

### Agent Steering vs Launch (`agent-steering-vs-launch.md`)
Decision framework for when to steer an existing agent (via `write_agent`) vs launch a fresh agent (via `task` tool).

**Use when**: An agent is already running and new input arrives.

### Team Agent Pattern (`team-agent-pattern.md`)
Goal-oriented multi-agent teams with phases, milestones, and lifecycle management.

**Use when**: You have a time-bound goal (3-12 months) requiring specialized agents.

---

## 🚦 Quick Decision Tree

```
New work arrives
  │
  ├─ Can I do it in ≤5 tool calls?
  │   → DO IT YOURSELF
  │
  ├─ Do I need to gather status from multiple domains?
  │   → USE ORCHESTRATOR PATTERN
  │
  ├─ Is it independent research/analysis across many files?
  │   → LAUNCH EXPLORE AGENT
  │
  ├─ Does it need full toolset + multi-step reasoning?
  │   → LAUNCH GENERAL-PURPOSE AGENT
  │
  ├─ Is this a follow-up to a running agent in the same task?
  │   → STEER (write_agent)
  │
  └─ Is it a cron/scheduled job?
      → ALWAYS LAUNCH FRESH
```

---

## 🎓 Learning Path

1. **Start here**: Read `delegation-decision.md` — understand when to delegate
2. **Then**: Read `sub-agent-task-schema.md` — learn how to structure delegation
3. **For coordination**: Read `orchestrator-prompt.md` — coordinate multiple agents
4. **For parallel work**: Read `parallel-coordination.md` — run agents simultaneously
5. **For steering**: Read `agent-steering-vs-launch.md` — when to steer vs launch
6. **For goal-based teams**: Read `team-agent-pattern.md` — build agent teams

---

## 🔗 Integration with Other Systems

These patterns integrate with:
- **Agent definitions** (`.github/agents/*.agent.md`) — where agent identities live
- **Memory system** (`../memory/`) — how agents persist state
- **Skills** (if you adopt them) — reusable procedures agents can invoke
- **Task tool** — the mechanism for launching agents

---

## 🤝 Contributing Patterns

Found a pattern that works well? Document it using this structure:

1. **Pattern name** — clear, descriptive
2. **When to use** — specific trigger conditions
3. **The pattern** — step-by-step procedure
4. **Examples** — concrete walkthrough
5. **Anti-patterns** — what NOT to do
6. **Integration points** — how it connects to other patterns

Submit a PR with your pattern!

---

## 📚 Further Reading

- [Agent definitions README](../.github/agents/README.md) — how to create agents
- [Memory system](../memory/4-tier-system.md) — how agents persist state
- [Examples](../examples/) — full system walkthroughs
- [The Agentic Development Blueprint](https://htek.dev/blueprints/the-agentic-development-blueprint) — complete guide
