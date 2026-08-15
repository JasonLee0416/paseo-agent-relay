---
name: paseo-agent-relay
description: Coordinate a Paseo task across Claude Code, Codex, or other configured AI providers while preserving workspace state, decisions, validation, and external side effects. Use when the user asks to switch providers, continue after a confirmed quota or usage-limit failure, hand work to another Paseo agent, or design a safe provider-relay workflow. Do not claim to know remaining provider quota unless Paseo exposes that data or the user supplies it.
---

# Paseo Agent Relay

Keep one task moving across multiple AI providers without losing context or repeating side effects. Treat the current agent as the coordinator and give implementation ownership to one editing worker at a time.

## Prepare the relay

1. Read and follow the `paseo` skill before operating Paseo agents or workspaces.
2. Identify the current task, acceptance criteria, workspace, active worker, and any irreversible or external actions already taken.
3. Call `list_profiles` and read every profile's notes before selecting a replacement worker.
4. Prefer a user-requested profile. Otherwise choose the profile whose notes best match the task.
5. If no profile fits, use `list_providers`, then `list_models` or `inspect_provider` only when model IDs or settings are needed. Never guess provider, model, mode, thinking-option, or feature IDs.
6. Keep the same workspace unless the user explicitly requests isolation or the task requires a separate worktree.

## Decide whether to switch

Relay when at least one of these conditions is true:

- The user explicitly asks to use another provider or agent.
- The user supplies credible remaining-usage information and requests a switch at a stated threshold.
- The provider or worker explicitly reports a quota, credit, or usage-limit failure.
- A future Paseo capability exposes provider usage and the configured threshold is reached.

Do not silently classify every failure as quota exhaustion. Distinguish:

- **Confirmed usage limit:** relay to an eligible provider.
- **Transient rate limit or network failure:** make only a bounded retry with the current provider unless the user asked for immediate failover.
- **Authentication or configuration failure:** report the configuration problem and use another provider only if doing so remains within the user's request.
- **Unknown failure:** preserve the error text, avoid guessing, and ask for direction only if safe progress is impossible.

Paseo currently exposes provider availability and model configuration, but not a guaranteed cross-provider remaining-token or remaining-credit counter. Never present estimated quota as measured fact.

## Stop at a safe boundary

Before relaying:

1. Let an in-flight tool call or file mutation finish when safe.
2. Capture the current workspace and Git state.
3. Record validation already run and its exact result.
4. Record external side effects such as pushed commits, opened pull requests, created records, sent messages, deployments, or payments.
5. Identify the single next action the receiving worker should take.

Never replay an external or destructive action merely because it appears in the handoff. Verify its current state first.

## Build the handoff packet

Use this structure in the receiving worker's initial prompt:

```markdown
## Task

## Why this handoff occurred

## Workspace

## Current state

## Relevant files

## Git and workspace changes

## Validation

## Decisions

## Attempts and failures

## External side effects

## Next action

## Acceptance criteria

## Constraints
```

Make the packet self-contained. Include file paths, branch names, commit or PR links, concrete error messages, and unresolved decisions when relevant. Summarize private conversational context instead of copying full transcripts. Never transfer credentials, authentication files, session databases, private provider state, or secrets.

## Launch the receiving worker

1. Materialize the selected profile into `create_agent`:
   - combine its provider and model as the `provider/model` value;
   - copy `modeId`, `thinkingOptionId`, and `featureValues` into `settings` when present.
2. Use the existing `workspaceId` by default.
3. Title the worker `[Relay] <concise task>`.
4. Put the complete handoff packet in `initialPrompt`.
5. Leave `notifyOnFinish` enabled.
6. Report the returned agent and workspace identifiers.

Do not archive or delete the previous worker automatically. Retain it as an audit trail unless the user asks to clean it up.

## Control concurrency and side effects

- Assign file-editing ownership to one worker at a time.
- Allow parallel read-only reviewers only when the user requests them or the review is clearly independent.
- Require a receiving worker to inspect current files and remote state before continuing.
- Prefer idempotent checks before any external write.
- Avoid bouncing between providers. Return to a recovered provider only on user request, fresh availability evidence, or a natural task boundary.

## Handle completion

Do not poll running agents. Rely on Paseo completion notifications.

When the receiving worker finishes:

- If complete, verify the acceptance criteria and summarize the result to the user.
- If incomplete but actionable, send one focused follow-up with the missing work.
- If it reaches a confirmed usage limit, build a new packet containing its additional progress and relay to the next eligible provider.
- If no eligible provider remains, report the blocker, preserved state, and safest resume point.

Create a heartbeat only when the user explicitly asks to watch, retry, or babysit the process. Bound it with a deadline, expiration, or maximum run count. Remember that the coordinating provider can also become unavailable.

## Report each relay

Tell the user:

- what triggered the relay;
- the previous and target provider/model;
- which workspace is being continued;
- what context and side effects were preserved;
- the new agent ID;
- whether monitoring is active.

Be explicit when exact quota data is unavailable.
