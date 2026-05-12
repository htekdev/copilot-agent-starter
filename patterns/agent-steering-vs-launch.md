# Agent Steering vs Launch Decision

**The core question**: Does this message CONTINUE an existing conversation, or START a new one?

---

## When to Steer (write_agent)

Use `write_agent` to inject into a running/idle background agent **WHEN ALL are true**:

✅ An IDLE agent exists in the SAME domain as the new request
✅ The message is a **follow-up** (correcting, clarifying, or continuing prior work)
✅ The agent has **context that would be lost** by launching fresh (names, decisions, partial work)
✅ **NOT a cron dispatch** (cron always gets fresh agents — absolute rule)

### Examples of Valid Steering

```markdown
# User said "add eggs to the list" — shopping agent has cart context
write_agent(agent_id: "shopping-abc", message: "Also add eggs to the H-E-B cart")

# User corrected a misidentified item — finance agent has the discussion
write_agent(agent_id: "finance-xyz", message: "No, the Savor is the subscription card")

# User wants to continue a planning conversation
write_agent(agent_id: "meal-abc", message: "What about Thursday dinner?")

# Agent asked for missing data, user provides it
write_agent(agent_id: "research-123", message: "The API key is in .env.local")
```

---

## When to Launch Fresh (task tool)

Launch a new agent **WHEN ANY is true**:

✅ New topic unrelated to any running agent's work
✅ No idle agents exist with relevant context
✅ High-quality results needed with no dependency on prior context (clean slate)
✅ Standalone request that doesn't benefit from prior conversation
✅ **Unsure?** → Launch new (safer — clean context never hurts)
✅ **ALL cron-dispatched jobs** (absolute rule — zero exceptions)

### Examples of Launch Fresh

```markdown
# New unrelated request
task(agent_type: "meal-planner", prompt: "Plan meals for next week")

# Cron-triggered job
task(agent_type: "daily-briefing", prompt: "Compile morning briefing")

# No relevant idle agent exists
task(agent_type: "code-review", prompt: "Review PR #42")

# High-quality analysis needed
task(agent_type: "general-purpose", prompt: "Investigate performance regression")
```

---

## The Decision Flow

```
1. Check: Is there an IDLE agent in list_agents()?
   NO → Launch fresh
   
2. Check: Is that agent in the SAME domain as this request?
   NO → Launch fresh
   
3. Check: Is this a FOLLOW-UP to that agent's prior work?
   (correcting, clarifying, continuing a discussion)
   NO → Launch fresh
   
4. Check: Does that agent have CONTEXT that would be lost?
   (names, decisions, partial calculations, conversation state)
   NO → Launch fresh
   
5. Check: Is this a CRON dispatch?
   YES → Launch fresh ALWAYS (absolute rule)
   
6. All conditions met → STEER via write_agent
```

---

## Context Preservation vs Clean Slate

### Context Worth Preserving

✅ Partial work (half-built shopping list, draft plan)
✅ Conversation history (discussed options, made decisions)
✅ Named entities (specific cards, accounts, repos)
✅ Calculations or analysis (budget breakdown, performance metrics)
✅ User corrections ("no, I meant X, not Y")

### Context NOT Worth Preserving

❌ Stale timestamps (yesterday's data)
❌ Completed tasks (agent finished its job)
❌ Unrelated topics (agent did X, now you want Y)
❌ Different domains (finance agent idle, but you want meal planning)
❌ Hours-old context (agent ran this morning, now it's evening)

---

## Run Isolation Guard (Critical for Pipeline Agents)

**⚠️ NEVER steer across production runs / video uploads / independent requests.**

Only steer within the SAME `run_id`, `upload_id`, or request instance. If a new production run, video upload, or independent request arrives → **ALWAYS launch fresh**.

### Why

Cross-run contamination corrupts transcripts, research, deliverables, and publish targets.

### Examples

```markdown
# ✅ CORRECT — follow-up within same run
write_agent(agent_id: "editor-abc", message: "YouTube URL is now available: https://...")

# ❌ WRONG — new video into existing session
write_agent(agent_id: "editor-abc", message: "New video uploaded: C:\vidpipe\new-video.mp4")
# ^ This contaminates the first run's context. Launch fresh instead.
```

---

## Cron Exception (Absolute Rule)

**Cron dispatches MUST ALWAYS launch fresh agents via `task` tool. NEVER use `write_agent` for cron-dispatched instances.**

The steering protocol is ONLY for interactive follow-ups within the same request/run.

### Why

Steering cron dispatches into existing agents pollutes their context with irrelevant messages from different time periods. This degrades performance and causes agents to receive stale or contradictory instructions.

### Example

```markdown
# ❌ WRONG
# Daily briefing cron fires at 6 AM
# Reusing yesterday's briefing agent
write_agent(agent_id: "briefing-yesterday", message: "Run today's briefing")

# ✅ CORRECT
# Launch fresh every time
task(agent_type: "daily-briefing", name: "briefing-today", prompt: "Compile briefing for May 12, 2026")
```

---

## When in Doubt: Launch Fresh

**Default to launching new agents.** The cost of a fresh agent is ~30-60s startup time. The cost of polluted context is:
- Degraded output quality
- Confused behavior
- Agents referencing stale data
- Debugging nightmares

Clean slate > preserved context when context relevance is uncertain.

---

## Comparison Table

| Scenario | Steer (write_agent) | Launch Fresh (task) |
|----------|---------------------|---------------------|
| Follow-up in same task | ✅ | ❌ |
| New production run / video | ❌ | ✅ |
| Cron-triggered job | ❌ | ✅ |
| Correction to ongoing work | ✅ | ❌ |
| Unrelated request, same agent type | ❌ | ✅ |
| Providing missing data agent asked for | ✅ | ❌ |
| User says "also..." or "actually..." | ✅ | ❌ |
| Agent finished its job hours ago | ❌ | ✅ |
| Unsure whether to steer or launch | ❌ | ✅ (default) |

---

## Anti-Patterns

❌ **Funneling every task through write_agent** just because an agent is idle
❌ **Steering cron jobs** into existing agents (absolute prohibition)
❌ **Injecting unrelated work** into an idle agent in a different domain
❌ **Assuming context is still relevant** hours after agent's last turn
❌ **Using write_agent for complex new requests** that deserve clean context
❌ **Steering across production runs** (video pipeline, content releases, etc.)

---

## Integration with Other Patterns

- **Delegation decision** → Covers whether to delegate at all; this pattern covers HOW
- **Cron dispatch** → Contains the absolute rule for cron jobs (always fresh)
- **Orchestrator pattern** → Orchestrators always launch fresh agents
- **Team standup** → Team agents always launch fresh sub-agents for check-ins

---

## Example Scenarios

### Scenario 1: Shopping List (STEER)
```
User: "Add milk to the list"
Agent launches shopping-agent-abc
Agent: "Added milk. Anything else?"
User: "Also eggs"
→ STEER (write_agent to shopping-agent-abc with "Also eggs")
```
**Why**: Follow-up in same shopping session, agent has cart context.

### Scenario 2: Daily Briefing (LAUNCH FRESH)
```
Cron fires at 6 AM daily
Yesterday: briefing-agent-123 ran and completed
Today: Cron fires again
→ LAUNCH FRESH (task tool with agent_type: daily-briefing)
```
**Why**: Cron job — always fresh. Yesterday's agent is irrelevant.

### Scenario 3: Video Pipeline (LAUNCH FRESH)
```
Video 1 uploaded → editor-agent-abc processes it
Video 2 uploaded 2 hours later
→ LAUNCH FRESH (task tool with agent_type: content-editor)
```
**Why**: New production run — must have clean context. Run isolation.

### Scenario 4: User Correction (STEER)
```
Agent: "Categorized $142 as 'Dining Out'"
User: "No, that's the electric bill"
→ STEER (write_agent with correction)
```
**Why**: Immediate correction to ongoing work, agent has transaction context.

### Scenario 5: Unrelated Request (LAUNCH FRESH)
```
meal-planner-abc is idle (finished planning)
User: "Check my calendar for conflicts"
→ LAUNCH FRESH (task tool with agent_type: calendar-agent)
```
**Why**: Different domain, no relevant context in meal-planner.

---

## Summary

**Steer**: Same task, follow-up, preserving valuable context, not cron.
**Launch**: New task, cron job, unrelated work, clean slate needed, or unsure.

When in doubt → **Launch fresh**.
