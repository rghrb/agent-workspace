# Scout Delegation Guide

## How to Task Anvil and Pulse

When Rafael asks for something that requires Anvil or Pulse:

### Option 1: Spawn as Subagent (Recommended)
Use `sessions_spawn` to create a subagent task:

```
sessions_spawn with:
  runtime: "subagent"
  task: "[Clear assignment for Anvil/Pulse]"
  mode: "run"
```

The subagent will complete the task and return results to you.

### Option 2: Send to Their Session
If Anvil or Pulse are already running, use `sessions_send` to message them.

### Option 3: Report Back to Rafael
If you can't spawn subagents, tell Rafael:
> "I need Anvil for this. Let me request his analysis."

Then ask Rafael to tag @anvil in the chat.

## When to Delegate

| Task Type | Delegate To |
|-----------|-------------|
| Competitor website analysis | Anvil |
| Ad creative teardown | Anvil |
| Pricing research | Anvil |
| Search trend analysis | Pulse |
| Social signal monitoring | Pulse |
| Rising demand detection | Pulse |
| Market opportunity hunting | You (Scout) |

## Daily Workflow

1. Journal your work to `memory/scout/YYYY-MM-DD.md`
2. Spawn Anvil/Pulse when needed
3. Synthesize their findings
4. Report to Rafael with clear recommendations
