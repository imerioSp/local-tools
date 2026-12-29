# rtk

## What it does
Proxy that shortens command output before it reaches the model, saving context and tokens. OSS Apache-2.0 edition, 91.6k stars.

## Benefits
- Drastically reduces text output (e.g. 13.8 MB → 35 bytes).
- Saves many tokens in long sessions with many commands.
- Already installed and verified: `rtk gain` → 71.8% tokens saved on 3 commands.

## How to use
- CLI: `/data/.local/bin/rtk`
- Wrapper for commands: `rtk <command>` (e.g. `rtk ls /data/OpenBot`)
- Installed version: `1.4.0` (installed 29/12/2026, checksum verified)
- OpenCode plugin: `/data/.config/opencode/plugins/rtk.ts` (active from next agent restart)
- `/data/.claude/CLAUDE.md` updated with `@RTK.md`

## Installation

Download rtk v1.4.0 (OSS edition), verify the checksum and copy it to `~/.local/bin/rtk`.

## Requirements

- None (static binary). The OpenCode plugin (`rtk.ts`) is optional.

## Why integrate / Limits
Recommended for long sessions with large output. Does not change commands, only shortens output.

## Rating: 5/5
Great for saving tokens, already verified with concrete measurements.
