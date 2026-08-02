# Agentic Ledger skill for OpenClaw

A ClawHub skill that gives OpenClaw agents cost visibility with teeth:
every call recorded locally, budget walls that refuse calls over the line,
and replay of real runs on free local models.

The skill itself is instructions; the recording is done by
[Agentic Ledger](https://github.com/ShekharBhardwaj/AgenticLedger), a local
proxy (`pip install agentic-ledger`). Local-first, no account, no telemetry.

## Install

```bash
clawhub install agentic-ledger
```

If OpenClaw runs in Docker and this fails with
`ENOENT ... mkdir '/home/node'`, clawhub is trying to use the container's
path on your host. Install to the host side of the mount instead; the
container sees it automatically:

```bash
clawhub --workdir ~/.openclaw/workspace install agentic-ledger
```

Then ask your agent to set up the ledger, or run the setup by hand:

```bash
pip install agentic-ledger
agenticledger start
agenticledger connect openclaw
```

`connect openclaw` handles Docker installs (host.docker.internal) and backs
up your config before touching it. Restart the gateway, then open
http://localhost:8000.

## Publish (maintainer notes)

```bash
clawhub login
clawhub publish "$PWD/agentic-ledger" --slug agentic-ledger \
  --name "Agentic Ledger" --version 0.1.0 \
  --topics cost-tracking,budgets,observability --dry-run
```

Note: the path must be absolute; clawhub CLI v0.23.x rejects relative
paths with "Path must be a folder".

Drop `--dry-run` when the plan looks right.

## License

MIT. See [LICENSE](LICENSE).
