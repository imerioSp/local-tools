# context-mode

## What it does
Plugin that keeps large tool output out of the agent's context. Local, zero telemetry. ELv2 license (free to use even at work, not allowed to offer as a hosted service), 45.1k stars.

## Benefits
- Drastically reduces context used (e.g. 1821-byte output → 5 bytes in context).
- No telemetry.
- Already installed and verified: `setup --agents opencode` PASS on all 13 doctor checks.

## How to use
- Installed with `npm -g` (version `2.2.25`).
- Setup command: `setup --agents opencode`
- Active for OpenCode from next agent restart.
- Version indicated in inventory: `4.1.2` (registry note: v2.2.25)

## Installation

```bash
npm install -g context-mode
setup --agents opencode
```

Installed version: `2.2.25`.

## Requirements

- Node.js and npm.
- OpenCode as the agent runtime for the setup command.

## Why integrate / Limits
Useful in long sessions with many turns and heavy tool output. In short sessions the effect is minimal but harmless.

## Rating: 5/5
Effective plugin for saving context, already verified with 13 checks passed.
