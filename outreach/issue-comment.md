# OpenClaw issue comment (post after the skill is live on ClawHub)

Post on #25248 first. If it lands well, a shorter one-liner variant (bottom)
can go on the sibling issues #15797, #13219, #9696, #19400. Do not paste the
same text five times; that reads as spam.

## Comment for #25248

For anyone landing here from search: this now exists as a ClawHub skill, no
core changes needed, which matches where this issue ended up.

```
clawhub install agentic-ledger
```

(Docker installs: if that errors with `mkdir '/home/node'`, use
`clawhub --workdir ~/.openclaw/workspace install agentic-ledger`; the
container picks it up through the mount.)

It wires OpenClaw through a small local proxy (Docker installs handled,
config backed up first) and gives you:

- every call recorded locally: tokens, cost, latency, errors, with a live dashboard
- per-session and per-model breakdowns, loop tracking for long runs
- budget walls: past a daily or per-session cap the proxy refuses the call, it does not just alert
- replay: re-run a captured session on another model (a free local one counts) and see how it held up before you switch

Local-first: no account, no cloud, no telemetry. Skill:
https://github.com/ShekharBhardwaj/openclaw-agentic-ledger
Recorder underneath: https://github.com/ShekharBhardwaj/AgenticLedger

## One-liner for the sibling issues

Cost tracking with budget enforcement now exists as a ClawHub skill
(`clawhub install agentic-ledger`), details in
https://github.com/openclaw/openclaw/issues/25248#issuecomment-<id>.
