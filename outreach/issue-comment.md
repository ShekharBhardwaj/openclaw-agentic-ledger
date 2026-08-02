# OpenClaw outreach comment

Reality check 2026-08-02: #25248, #15797, #9696, #19400 are closed AND
locked (uncommentable). #13219 is open and unlocked and asks for exactly
what the ledger records, so it gets the one comment, tailored to its ask.
No other threads; one comment total is the polite dose.

## Comment for #13219

Not native, but this exists today as a ClawHub skill plus a small local
proxy, and it records more than the wishlist in this issue:

```
clawhub install agentic-ledger
```

Every LLM call is captured with model, input/output tokens, cache reads
and writes, cost, latency, and errors. Instead of a JSONL you parse
yourself, you get a queryable local API (`/api/reports?days=7` returns
the per-model and per-agent breakdown ready-made) and a live dashboard
with loop tracking for long runs. Two things the log-file approach can't
do: budget walls (past a daily or per-session cap the proxy refuses the
call, it does not just record it), and replay (re-run a captured session
on another model, a free local one counts, and see how it held up before
switching your model mix).

Local-first: no account, no cloud, no telemetry, everything stays on
your machine. Docker installs are handled (the skill notes the
workarounds). Skill: https://github.com/ShekharBhardwaj/openclaw-agentic-ledger
Recorder: https://github.com/ShekharBhardwaj/AgenticLedger
