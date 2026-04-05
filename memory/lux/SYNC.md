# Lux Memory Sync

This file is read by Lux in BOTH web chat and Telegram sessions.
Update this when you want Lux to remember something across all channels.

## Current Status
- Date: 2026-04-05
- Squads: 2 active (Research + Builders)
- Agents: 8 total
- Self-improving skill: Enabled for all squad agents
- Active Project: AccuFlow (AI automation for Belgian accountants)
- Website: https://rghrb.github.io/accuflow/
- **Gateway Status: SHUTDOWN INITIATED** - All agents saving memory
- **Last Update:** Scout (Squad 1 Research Lead) memory saved

## Key Facts
- Rafael is building businesses with agent squads
- Goal: make money (physical products + software)
- Squad 1 (Research): Scout 🔭, Anvil ⚒️, Pulse 📈
- Squad 2 (Builders): Forge 🔨, Slate 🌐, Stack ⚡, Ship 🚀
- 3 Telegram bots: Lux, Scout, Forge
- **Lux (me) is the CEO** — coordinating all squads and agents
- **Nox no longer exists** — Lux is the sole CEO agent

## Active Projects
- **AccuFlow** - AI automation for Belgian accountants (in development)
- Research phase: Awaiting Scout/Anvil/Pulse activation for market research

## Squad 1 Research Status (Scout Reporting)
- Scout 🔭: Memory saved, standing by
- Anvil ⚒️: Standby (not yet spawned)
- Pulse 📈: Standby (not yet spawned)
- Research databases: Empty, ready for input
- Anvil activation test: Documented but not executed

## Decisions Made
- Using separate Telegram bots per squad for clean routing
- Squad leads delegate to members via subagent spawning
- All agents journal daily
- Memory isolation: Squads cannot access each other's memory
- Lux (me) has read access to all memory for coordination
- Lux memory syncs between web chat and Telegram via `memory/lux/SYNC.md`

## Memory Structure
**Squad 1 (Research):** `memory/squad1/` — opportunities, competitors, trends
**Squad 2 (Builders):** `memory/squad2/` — projects, tech-stack, deployments
**Lux (me):** `memory/lux/` — personal memory, synced across all channels
**Agent journals:** `memory/{agent}/` — daily journals, squad-only access
