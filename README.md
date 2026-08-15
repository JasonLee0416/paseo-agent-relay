# Paseo Agent Relay

Paseo Agent Relay is a reusable skill for continuing one development task across Claude Code, Codex, and other AI providers configured in [Paseo](https://github.com/getpaseo/paseo).

It creates a structured handoff at a safe work boundary, preserves workspace and Git state, records validation and external side effects, and starts the next Paseo worker with enough context to continue without blindly repeating actions.

## What it handles

- User-requested provider or agent changes
- Confirmed provider quota or usage-limit failures
- Same-workspace continuation through a new Paseo agent
- Safe transfer of decisions, failed attempts, validation, and next actions
- Bounded multi-provider relay without concurrent editing conflicts

## Important limitation

Paseo currently exposes provider availability and model configuration, but not a guaranteed unified counter for remaining tokens or credits across providers. The skill therefore switches on explicit user input, confirmed usage-limit errors, or future usage data exposed by Paseo. It does not invent quota measurements.

## Install

```bash
npx skills add JasonLee0416/paseo-agent-relay
```

Then invoke it with a request such as:

```text
Use $paseo-agent-relay to continue this task with another configured provider if the active worker reaches a confirmed usage limit.
```

The distributable skill is in [`skills/paseo-agent-relay`](skills/paseo-agent-relay).

## Safety model

Only one worker owns file edits at a time. Handoffs record external side effects, never transfer credentials or private provider session data, and require the next worker to inspect current state before acting.
