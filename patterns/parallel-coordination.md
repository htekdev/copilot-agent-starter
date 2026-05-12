# Parallel Agent Coordination

How to launch multiple agents simultaneously, handle failures gracefully, and collect results efficiently.

---

## When to Use

✅ You have independent work that can run in parallel
✅ Each piece of work is in a different domain (finance, content, infrastructure)
✅ No dependencies between tasks
✅ Time-sensitive (need results fast)
✅ Graceful degradation OK (one failure doesn't block others)

**Use cases**: System check-ins, multi-domain audits, parallel research threads, batch processing.

---

## The Pattern

```
Launch All → Wait for All → Collect Results → Handle Failures → Compile Report
```

### Step 1: Launch All Agents in Parallel

Use the `task` tool with `mode: "background"` for ALL agents in a single response:

```markdown
task(agent_type: "finance-manager", mode: "background", name: "finance-check", ...)
task(agent_type: "content-manager", mode: "background", name: "content-check", ...)
task(agent_type: "ci-monitor", mode: "background", name: "ci-check", ...)
```

**Key**: All `task` calls in ONE response = parallel execution.

### Step 2: Wait for Completion

Use `read_agent` with `wait: true` to block until each agent finishes:

```markdown
read_agent(agent_id: "finance-check", wait: true)
read_agent(agent_id: "content-check", wait: true)
read_agent(agent_id: "ci-check", wait: true)
```

**Timeout**: Default is 30s. For longer work, increase: `read_agent(..., wait: true, timeout: 180)`

### Step 3: Collect Results

Parse each agent's output for structured data:

```python
finance_result = read_agent("finance-check")
# Expected format: STATUS: updates|nothing, REPORT: "..."

content_result = read_agent("content-check")
ci_result = read_agent("ci-check")
```

### Step 4: Handle Failures Gracefully

**Never let one agent's failure block the others.**

```python
results = []
failed = []

for agent_id in ["finance-check", "content-check", "ci-check"]:
    try:
        result = read_agent(agent_id, wait: true, timeout: 180)
        if result.status == "completed":
            results.append(parse_result(result))
        else:
            failed.append(f"{agent_id}: {result.status}")
    except TimeoutError:
        failed.append(f"{agent_id}: timeout after 180s")
```

### Step 5: Compile Report

Aggregate only successful results. Note failures.

```markdown
🤖 System Check-In

💰 Finance: Rent due Friday. Electric bill paid.
📝 Content: 3 posts scheduled this week.
⚠️ CI Monitor: [timeout after 180s — will retry next cycle]

✅ 2/3 agents reported. 1 timeout.
```

---

## Performance Targets

| Metric | Target | Why |
|--------|--------|-----|
| Agent startup | <30s each | Fast enough for interactive use |
| Agent completion | <3 min each | Reasonable for typical domain checks |
| Total orchestration | <5 min | Acceptable for scheduled jobs |
| Timeout threshold | 3 min default | Balance between wait time and completion rate |

---

## Error Handling Strategies

### Strategy 1: Collect What You Can

Don't wait forever for stragglers. Set timeouts. Report partial results.

```markdown
✅ 4/5 agents reported
⚠️ 1 agent timed out — will retry next cycle
```

### Strategy 2: Diagnostic Alerts

If >30% of agents fail → something is systematically wrong.

```markdown
🔴 ALERT: 3/5 agents failed
- finance-manager: timeout
- content-manager: error (auth expired)
- ci-monitor: timeout

Possible cause: Network issues or high system load
```

### Strategy 3: Retry Logic (Optional)

For time-sensitive work, retry failed agents once:

```python
if agent_failed(agent_id):
    retry_result = launch_and_wait(agent_type, timeout=180)
    if retry_result.success:
        results.append(retry_result)
    else:
        failed.append(f"{agent_id}: failed after retry")
```

---

## Example: System Check-In

### Code

```markdown
# Step 1: Launch all domain agents in parallel
task(agent_type: "finance-manager", mode: "background", name: "fin", prompt: "Check your domain. Return STATUS: updates|nothing, REPORT: [summary]")
task(agent_type: "content-manager", mode: "background", name: "content", prompt: "Check your domain. Return STATUS: updates|nothing, REPORT: [summary]")
task(agent_type: "ci-monitor", mode: "background", name: "ci", prompt: "Check your domain. Return STATUS: updates|nothing, REPORT: [summary]")

# Step 2: Wait for all
fin_result = read_agent("fin", wait=true, timeout=180)
content_result = read_agent("content", wait=true, timeout=180)
ci_result = read_agent("ci", wait=true, timeout=180)

# Step 3: Parse results
fin_status = parse_status(fin_result)        # "updates"
content_status = parse_status(content_result) # "nothing"
ci_status = parse_status(ci_result)          # "updates"

# Step 4: Compile (omit content-manager — no updates)
🤖 System Check-In — May 12, 2026 3:15 PM

💰 Finance Manager:
Rent due Friday ($1,850). Electric bill paid.

🔧 CI Monitor:
main branch failing on Node 18 tests

✅ All agents checked in. 2/3 had updates.
```

---

## Anti-Patterns

❌ **Sequential launches**: Launching agents one at a time (wastes time)
❌ **Blocking on first failure**: Giving up if one agent fails
❌ **No timeouts**: Waiting forever for an agent that's stuck
❌ **Hiding failures**: Not reporting which agents failed
❌ **Duplicate work**: Doing the same checks yourself that agents already did

---

## Comparison: Sequential vs Parallel

### Sequential (BAD)
```
Launch finance → wait 2min → done
Launch content → wait 2min → done
Launch CI → wait 2min → done
Total: 6 minutes
```

### Parallel (GOOD)
```
Launch finance + content + CI simultaneously
Wait for all (longest = 2min)
Total: 2 minutes
```

**Speedup**: 3x faster for 3 agents, scales linearly.

---

## Integration with Other Patterns

- **Orchestrator pattern**: Uses parallel coordination to dispatch domain agents
- **Team standup**: Team agents use parallel coordination for sub-agent check-ins
- **Batch processing**: Processing multiple items independently

---

## Advanced: Dynamic Agent Discovery

Instead of hardcoding agent list, discover dynamically:

```python
# Discover all domain agents
all_agents = glob(".github/agents/*.agent.md")

# Filter out orchestrators, task agents, teams
domain_agents = filter_domain_agents(all_agents)

# Launch all in parallel
for agent in domain_agents:
    task(agent_type=agent.name, mode="background", ...)

# Collect all
results = []
for agent in domain_agents:
    result = read_agent(agent.id, wait=true, timeout=180)
    results.append(result)
```

---

## Summary

**Launch all → Wait for all → Handle failures gracefully → Compile once → Report once**

Parallel coordination is how you scale agent systems without sacrificing speed. Use it whenever you have independent work across multiple domains.
