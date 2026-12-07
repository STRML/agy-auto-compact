# agy-auto-compact (Archived)

> **Deprecated / archived:** Antigravity (`agy`) support now lives in **[STRML/harness-cache-warmer](https://github.com/STRML/harness-cache-warmer)** (formerly `STRML/cc-cache-warmer`), which unifies Claude Code and `agy` into one plugin with `compact` and `handoff` modes, native `agy` plugin packaging, and `cmux`/`herdr`/`hc`/`tmux` support.
>
> **Migration:**
> 1. Remove the `"auto-compact"` block from `~/.gemini/config/hooks.json` and delete `~/.local/bin/agy-auto-compact`.
> 2. Install the replacement: `agy plugin install https://github.com/STRML/harness-cache-warmer` (or symlink a local clone into `~/.gemini/config/plugins/harness-cache-warmer`).
> 3. Existing `AGY_AUTO_COMPACT_*` env vars still work, or configure `~/.config/harness-cache-warmer/config.json`.

---

Idle auto-compact (and optional cache-warming) hook for Antigravity CLI (`agy`), ported from [STRML/cc-cache-warmer](https://github.com/STRML/cc-cache-warmer).

When an `agy` session with at least 200k tokens of context sits idle for 30 minutes, this hook types `/compact` into the session's pane and stops. If you set `AGY_AUTO_COMPACT_PINGS > 0`, it sends up to `N` short keep-alive turns first to hold the prompt cache, then compacts once.

> **Requires [cmux](https://github.com/manaflow-ai/cmux), [herdr](https://herdr.dev), or tmux 3.2+.** Antigravity hooks can't submit slash commands directly, so the hook drives the session's own terminal pane. `TERM_PROGRAM` selects the innermost multiplexer (`tmux` inside `herdr` uses `tmux`). In unsupported terminals it logs a skip and exits.

## How it works

```
turn ends (Stop hook)
      │
      ▼  detach timer, wait 2 s for transcript flush
context >= 200k tokens since last CHECKPOINT?
      │
      ▼  sleep AGY_AUTO_COMPACT_DELAY (default 1800 s)
guards: agy pid alive? session idle? no spinner? input box empty twice (1 s apart)?
      │
      ├─ pings < N ──▶ write state, type keep-alive prompt, press Enter ──▶ Stop arms next
      ├─ pings = N ──▶ write state, type /compact, press Enter ──▶ Stop sees done
      └─ pings > N ──▶ nothing until you send a real message
```

Enter submits the whole input box, so the hook presses Enter only while the box reads back its exact text alone. If you start typing before Enter lands, it aborts and logs `abort: input changed, left unsent`.

Subagents, swarm workers, and waiting swarm coordinators are skipped automatically. Any real message you send cancels pending timers and resets the cycle. Compaction `CHECKPOINT` records reset the measured context size to `0`, so an already-compacted session won't re-compact.

On cmux, the hook dismisses the turn-done notification produced by its own ping or `/compact` turn while leaving earlier unread notifications untouched.

## Install

1. Clone the repo and link the script onto your `PATH`:

```sh
git clone https://github.com/STRML/agy-auto-compact.git
mkdir -p ~/.local/bin
ln -sf "$PWD/agy-auto-compact/bin/agy-auto-compact" ~/.local/bin/agy-auto-compact
```

2. Merge `hooks.json.example` into `~/.gemini/config/hooks.json`:

```json
{
  "auto-compact": {
    "PreInvocation": [
      {
        "command": "~/.local/bin/agy-auto-compact PreInvocation",
        "timeout": 5,
        "type": "command"
      }
    ],
    "SessionEnd": [
      {
        "command": "~/.local/bin/agy-auto-compact SessionEnd",
        "timeout": 5,
        "type": "command"
      }
    ],
    "Stop": [
      {
        "command": "~/.local/bin/agy-auto-compact Stop",
        "timeout": 5,
        "type": "command"
      }
    ]
  }
}
```

## Settings

Set these environment variables before starting `agy`.

| Variable | Default | Meaning |
|---|---|---|
| `AGY_AUTO_COMPACT_DELAY` | `1800` | Idle seconds before firing (30 minutes). |
| `AGY_AUTO_COMPACT_MIN_TOKENS` | `200000` | Minimum context tokens since the last `CHECKPOINT` (20% of a 1M window). |
| `AGY_AUTO_COMPACT_PINGS` | `0` | Keep-alive pings before `/compact`. `0` compacts directly. |
| `AGY_AUTO_COMPACT_DISABLED` | unset | Set to `1` to disable the hook without editing `hooks.json`. |
| `AGY_AUTO_COMPACT_DATA` | `~/.cache/agy-auto-compact` | Directory for per-session state and `auto-compact.log`. |

## When it does nothing

Every skip is recorded in `$AGY_AUTO_COMPACT_DATA/auto-compact.log`.

| Log line | Cause |
|---|---|
| `skip: no supported terminal` | Not running in cmux, herdr, or tmux. |
| `skip: no agy pid` | Could not locate the owning `agy` process. |
| `skip: no transcript` | Transcript file does not exist yet. |
| `skip: small context` | Context since last `CHECKPOINT` is below `AGY_AUTO_COMPACT_MIN_TOKENS`. |
| `skip: session active` | A user message, model response, or `CHECKPOINT` landed after the timer armed. |
| `skip: agy exited` | The owning `agy` process exited (pid gone or reused). |
| `skip: cannot read screen` | Pane read failed, or no prompt box is visible (e.g. a modal permission prompt). |
| `skip: agent busy` | Spinner detected immediately above the input box. |
| `skip: draft in input` | Non-empty text in the input box. |
| `skip: done` | Session already compacted; your next message restarts the cycle. |
| `abort: input changed, left unsent` | Input box contents changed while typing; Enter was not pressed. |

## Tests

```sh
./bin/agy-auto-compact --self-test
```

## License

MIT
