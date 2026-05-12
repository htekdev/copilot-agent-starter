# Delegation Decision Flowchart

## The Core Question

**Should I do this work myself, or delegate to another agent?**

---

## Decision Flowchart

```
New task arrives
  │
  ├─ Can I complete in ≤5 tool calls?
  │   → DO IT YOURSELF
  │   Examples: Read a file, grep for a pattern, create a task, send a message
  │
  ├─ Is the task simple file operations on known files?
  │   → DO IT YOURSELF
  │   Examples: Edit a config file, view a specific path, create a new file
  │
  ├─ Is it independent research across many files/modules?
  │   → LAUNCH EXPLORE AGENT
  │   Examples: Find all usages of X, trace a flow across services, discover patterns
  │
  ├─ Does it need verbose command output (tests, builds, lints)?
  │   → LAUNCH TASK AGENT
  │   Examples: Run test suite, execute builds, install dependencies
  │
  ├─ Does it need the full toolset + multi-step reasoning?
  │   → LAUNCH GENERAL-PURPOSE AGENT
  │   Examples: Complex refactoring, new feature implementation, architecture changes
  │
  ├─ Is this a follow-up to a running agent in the same domain?
  │   AND agent has context that would be lost?
  │   → STEER (write_agent)
  │   Examples: "Also add X", "No, I meant Y", "What about Z?"
  │
  ├─ Is it a cron/scheduled job?
  │   → ALWAYS LAUNCH FRESH (never steer)
  │   Reason: Steering pollutes context with cross-run messages
  │
  └─ Unsure?
      → LAUNCH FRESH (default to clean slate)
```

---

## DO IT YOURSELF — When

✅ Task requires ≤5 tool calls
✅ Simple file operations (view, edit, create on known paths)
✅ Single grep/glob search
✅ Direct answers from available data
✅ Quick status checks
✅ Creating tasks/events/reminders

**Why**: Launching an agent has 30-60s overhead. For simple work, doing it yourself is faster.

### Examples
- "View `src/config.js`" → `view(path)`
- "Search for 'export function'" → `grep(pattern)`
- "Create a task to review PR" → `add_task(...)`
- "What's in the data directory?" → `view(path)`

---

## LAUNCH EXPLORE AGENT — When

✅ Task decomposes into many independent research threads
✅ Analyzing multiple separate areas of a codebase
✅ User asks several unrelated questions
✅ Complex cross-cutting investigation in a large/unfamiliar codebase
✅ Tracing flows across many modules

**Why**: Explore agents are optimized for parallel research with grep/glob/view. They're fast for discovery.

### Examples
- "How does authentication work across all services?" → parallel exploration
- "Find all places where X is used" → code search
- "What patterns exist in the test files?" → pattern analysis

### Anti-Patterns
❌ Don't launch explore for known file paths — just view them yourself
❌ Don't launch explore for single-file understanding — read it yourself
❌ Don't launch "just in case" — only when genuinely beneficial

---

## LAUNCH TASK AGENT — When

✅ Running tests (you only need pass/fail summary)
✅ Building code (you only need success/failure)
✅ Installing dependencies
✅ Running linters
✅ Any command with verbose output where you only care about the result

**Why**: Task agents capture full output but only surface it on failure. Keeps your context clean.

### Examples
- "Run the test suite" → only see failures
- "npm install" → only see errors
- "Build the project" → only see build failures

---

## LAUNCH GENERAL-PURPOSE AGENT — When

✅ Complex multi-step tasks requiring full toolset
✅ Feature implementation
✅ Refactoring across >10 files
✅ Architecture changes
✅ High-quality reasoning needed for a complex problem

**Why**: General-purpose agents have the full toolset and Sonnet-level reasoning. Use them for hard problems.

### Examples
- "Implement user authentication with JWT"
- "Refactor the data layer to use TypeScript"
- "Investigate this bug and fix it"

---

## STEER (write_agent) — When ALL Are True

✅ An IDLE agent exists in the SAME domain as this request
✅ Message is a follow-up (correcting, clarifying, continuing)
✅ Agent has CONTEXT that would be lost by launching fresh (names, decisions, partial work)
✅ NOT a cron dispatch

**Why**: Preserves context from prior turns. Avoids losing accumulated state.

### Examples
- Agent is building a shopping list, user says "also add milk"
- Agent categorized a transaction wrong, user corrects: "No, that's the subscription card"
- Agent proposed a plan, user wants to discuss: "What about option 2?"

---

## ALWAYS LAUNCH FRESH — When

✅ **ALL cron/scheduled jobs** (absolute rule)
✅ New topic unrelated to any running agent
✅ No idle agents with relevant context
✅ Unsure whether to steer or launch

**Why**: Cron jobs must get clean context. Steering them pollutes future runs with stale messages.

### Examples
- Daily briefing (cron job) → fresh
- Weekly report (cron job) → fresh
- System check-in (cron job) → fresh
- New unrelated request → fresh

---

## Priority Guideline

**When in doubt: launch new**. The cost of a fresh agent is ~30-60s startup time. The cost of polluted context is degraded output quality, confused behavior, and debugging nightmares.

Clean slate > preserved context when context relevance is uncertain.

---

## Cost/Benefit Analysis

| Approach | Startup Time | Context Quality | When to Use |
|----------|--------------|-----------------|-------------|
| Do it yourself | 0s | Perfect (you have all context) | ≤5 tool calls |
| Explore agent | ~30s | Fresh | Independent research |
| Task agent | ~30s | Fresh | Commands with verbose output |
| General-purpose | ~45s | Fresh | Complex multi-step work |
| Steer existing | ~5s | Preserved | Follow-up in same domain |

---

## Anti-Patterns

❌ **Over-delegation**: Launching agents for simple 1-2 tool-call tasks
❌ **Under-delegation**: Trying to do complex multi-step work yourself when an agent would do better
❌ **Steering cron jobs**: NEVER steer a cron-dispatched agent — always fresh
❌ **Steering unrelated work**: Don't inject new topics into idle agents just because they exist
❌ **Redundant exploration**: Launching explore agent then duplicating its work with your own grep/view calls

---

## Integration with Other Patterns

- **Orchestrator pattern** → Always launches fresh agents for each domain
- **Team standup pattern** → Always launches fresh agents for sub-agent check-ins
- **Agent steering pattern** → Defines the steering protocol once you've decided to steer
- **Parallel coordination** → Combines "launch fresh" for multiple independent agents

---

## Examples: Good vs Bad Decisions

### ✅ Good Decision #1
**Request**: "Find all TODO comments in the codebase"
**Decision**: DO IT YOURSELF
**Why**: Single grep call: `grep(pattern: "TODO", output_mode: "content")`

### ✅ Good Decision #2
**Request**: "How does the payment flow work across services?"
**Decision**: LAUNCH EXPLORE AGENT
**Why**: Requires analyzing API gateway, payment service, database layer — multiple independent threads

### ✅ Good Decision #3
**Request**: "Add eggs to the list" (shopping agent is idle with a cart in context)
**Decision**: STEER
**Why**: Follow-up to existing work, agent has the cart context

### ❌ Bad Decision #1
**Request**: "View src/utils.js"
**Decision**: Launching explore agent
**Why**: Simple single file read — just do `view(path)` yourself

### ❌ Bad Decision #2
**Request**: Daily briefing (cron job at 6 AM)
**Decision**: Steering yesterday's briefing agent
**Why**: Cron jobs MUST get fresh context — steering pollutes with stale data

### ❌ Bad Decision #3
**Request**: "Refactor 20 files to use new API"
**Decision**: Doing it yourself with 20 sequential edits
**Why**: Complex multi-step work — launch general-purpose agent for better quality
