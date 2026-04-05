# Anvil Activation Test

## Status
Anvil agent exists but needs to be spawned by Scout.

## Test
Ask Scout in the Research Squad group:
> "Scout, spawn Anvil to analyze competitorX.com"

## Expected Behavior
Scout should use `sessions_spawn` to create an Anvil subagent with the task.

## If It Fails
Scout may not have subagent spawning permissions. In that case:
1. Anvil and Pulse need their own Telegram bindings
2. Or Scout needs different tool configuration

## Alternative
Bind Anvil and Pulse to the same group with `requireMention: true` so they only respond when tagged.
