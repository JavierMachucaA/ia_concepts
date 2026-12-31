# 1 — 📊 Connect Monitoring

> 🗓️ Options checked in the official documentation on **2026-12-31**. The configuration has **not been tested** here.
> Start on your machine, with a test project.

## 🎯 What you will have

```mermaid
flowchart LR
    A["Claude Code"] --> C["OpenTelemetry<br/>Collector (local)"]
    B["Codex"] --> C
    P["OpenCode and Pi<br/>small plugin"] -.-> C
    C -->|"removes sensitive data"| D["📊 Storage<br/>and dashboard"] --> E["🔔 Alerts"]
```

The **collector** in the middle is important: you change the tool behind it without touching each harness, and you clean the
data in only one place.

## 1️⃣ Collector

It needs the *contrib* distribution, which includes the redaction processor. `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317   # only this machine

processors:
  attributes/privacy:
    actions:
      - key: user.email
        action: delete
  redaction:
    allow_all_keys: true
    blocked_values:                # mask known secret formats
      - "gh[pousr]_[A-Za-z0-9]{36}"
      - "AKIA[0-9A-Z]{16}"
      - "sk-[A-Za-z0-9_-]{32,}"

exporters:
  debug:
    verbosity: detailed            # first, look at what arrives

service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [attributes/privacy, redaction]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      processors: [attributes/privacy, redaction]
      exporters: [debug]
```

**Look at the output before you store anything.** When it is clean, change `debug` to your storage.

## 2️⃣ Claude Code

In the `env` block of `settings.json` [1]:

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "grpc",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4317"
  }
}
```

Do **not** enable `OTEL_LOG_USER_PROMPTS` or `OTEL_LOG_TOOL_CONTENT` at the beginning. `OTEL_LOG_TOOL_DETAILS` shows which
commands are run: it is useful for security, but it can contain secrets.

## 3️⃣ Codex

In your user file, `~/.codex/config.toml`: Codex ignores `otel` in the project file [2].

```toml
[otel]
environment = "dev"
exporter = { otlp-grpc = { endpoint = "http://localhost:4317" } }
log_user_prompt = false
```

## 4️⃣ OpenCode and Pi

Write a plugin or an extension that records, for each action: **date, session, tool, result, and duration**. Without
arguments or content. Pi has the `tool_execution_end` event for this [3].

## 5️⃣ The first dashboard

| Panel | Question |
|---|---|
| Sessions and cost per day | Is it normal? |
| Tools used and rejected | Does it try something strange? |
| Errors by tool | What should be improved? |
| MCP servers used | Do I know all of them? |

## ✅ Test it

- [ ] A normal session appears in the collector
- [ ] The email does **not** appear
- [ ] A **fake** key, with one of the formats above, appears masked
- [ ] Trying to read a fake `.env` leaves a record
- [ ] If the collector is off, the harness still works
- [ ] Port 4317 is not accessible from another machine

## 📚 Sources

1. Claude Code — [Monitoring usage](https://code.claude.com/docs/en/monitoring-usage)
2. Codex — [Advanced configuration](https://developers.openai.com/codex/config-advanced)
3. Pi — [Extensions](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md)

➡️ Next: [Defense plan](2-defense-plan.md)
