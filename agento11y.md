- [Links](#links)
- [Configuration](#configuration)
  * [Local only](#local-only)
  * [Custom OTLP endpoints](#custom-otlp-endpoints)
- [Commands](#commands)
  * [Setup and checks](#setup-and-checks)
  * [Launching coding agents](#launching-coding-agents)
  * [Local viewer](#local-viewer)
  * [Guards](#guards)
____

# Links

- [grafana/agento11y](https://github.com/grafana/agento11y) open source CLI,
  plugins and local app
- [agento11y: open source safety and observability for local coding
  agents](https://grafana.com/blog/agento11y-open-source-safety-and-observability-for-local-coding-agents-by-grafana-labs/)

# Configuration

- `agento11y claude install` (or `agento11y opencode install`) only wires the
  hooks into the agent; where sessions go is decided by the configuration
- without `AGENTO11Y_ENDPOINT`, `AGENTO11Y_AUTH_TENANT_ID` and
  `AGENTO11Y_AUTH_TOKEN`, nothing is sent to Grafana Cloud
- default capture mode `metadata_only` sends only model, token usage, tool
  names, timing and estimated cost to Cloud; `full` also sends prompts,
  responses and tool output
- guards send evaluated content to `AGENTO11Y_ENDPOINT` (if set) regardless of
  capture mode
- anonymous usage statistics of the CLI's own commands are sent to
  `stats.grafana.org` unless `AGENTO11Y_ANONYMOUS_USAGE_STATS=disabled` or
  `DO_NOT_TRACK=1` is set (both work in `config.env`)

## Local only

Equivalent to choosing `Local only` in `agento11y login`, plus disabling usage
statistics.

```sh
AGENTO11Y_LOCAL=true
SIGIL_LOCAL=true
AGENTO11Y_LOCAL_FORWARD=false
SIGIL_LOCAL_FORWARD=false
AGENTO11Y_ANONYMOUS_USAGE_STATS=disabled
```

## Custom OTLP endpoints

- metrics and traces can go to any OTLP endpoint (OpenTelemetry Collector,
  Grafana Alloy, Tempo); conversations (generations) need Grafana Agent
  Observability's HTTP API or an endpoint that supports its generation
  ingestion
- main connection (`config.env` or environment)
  * `AGENTO11Y_OTEL_EXPORTER_OTLP_ENDPOINT` (or `OTEL_EXPORTER_OTLP_ENDPOINT`)
  * `OTEL_EXPORTER_OTLP_HEADERS` (e.g. `Authorization=Basic <base64-value>`);
    without `Authorization`, Basic authorization is built from the tenant ID and
    token
  * `https` unless the endpoint is on this machine
- up to three extra destinations in `~/.config/agento11y/forwarding.toml`
  (mode `0600`)
  * each needs a unique `name` and `endpoint`, `otlp_endpoint` or both
  * `otlp_headers` is a string of comma-separated `name=value` pairs, not a
    TOML table
  * nothing is inherited from the main connection
  * plain-HTTP loopback OTLP endpoints are refused
  * reloaded on the next ingest or status read, without a daemon restart
- extra destinations are sent from the local daemon, so they need
  `AGENTO11Y_LOCAL=true` and `AGENTO11Y_LOCAL_FORWARD=true`
  (`AGENTO11Y_LOCAL_FORWARD=false` stops all forwarding)
- forwarding is best effort: one attempt per payload with a 10-second timeout,
  no retry; work in memory is lost on shutdown
- `metadata_only` reaches every destination unless
  `AGENTO11Y_CONTENT_CAPTURE_MODE=full`, which sends full content to all of them
- guard checks go to the main connection only; sessions imported by
  `agento11y history` are never forwarded
- `agento11y doctor` probes each OTLP endpoint and reports its HTTP status

```toml
destinations = [
  { name = "collector", otlp_endpoint = "https://otel.example.net/otlp", otlp_headers = "Authorization=Bearer <token>" },
]
```

# Commands

## Setup and checks

##### to check configuration, export pipelines and installed integrations (read-only)

```sh
agento11y doctor
```

##### to choose local capture or Grafana Cloud interactively

```sh
agento11y login
```

##### to print the bundled setup skill for a coding agent

```sh
agento11y skills list
agento11y skills show setup-coding-agent
```

##### to backfill sessions recorded before agento11y was installed

```sh
agento11y history
```

## Launching coding agents

Arguments after `--` are passed to the agent.

##### to launch Claude Code with local capture and a session tag

```sh
agento11y claude --local --tag project=installation -- --model opus
```

##### to launch OpenCode with local capture and a session tag

```sh
agento11y opencode --local --tag project=installation -- --model ollama/glm-5.4:cloud
```

##### to install the integration without launching the agent

```sh
agento11y claude install
agento11y opencode install
```

## Local viewer

##### to start the local receiver and open the viewer

```sh
agento11y local open
```

##### to manage the local receiver

```sh
agento11y local start
agento11y local status
agento11y local stop
```

## Guards

- custom rules are in `~/.config/agento11y/guards.toml` and apply to every
  agent connected to agento11y
- guards see the command passed to a tool, not what a script runs inside

##### to test a command against saved guard rules without executing it

```sh
agento11y guards test 'rm -rf ~/.ssh'
```
