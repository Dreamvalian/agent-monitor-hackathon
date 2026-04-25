# Agent Monitor — Hermes Dashboard Plugin (v3)

A comprehensive real-time monitoring dashboard plugin for the Hermes Agent web interface.

## Features

### Overview Tab
- **Health Radar** — SVG pentagon chart showing gateway, sessions, platforms, state, and overall health score (animated count-up)
- **System Status** — version, active sessions, gateway PID/state, platform connections, one-click restart
- **Usage Analytics** — 7-day token and cost breakdown with daily bar chart

### Sessions Tab
- Full session list with active/ended status badges
- Click-to-expand drawer showing session detail (ID, model, message count, tool calls, tokens, preview)

### Ops Tab
- **Config Snapshot** — captures and diffs runtime configuration
- **Activity Timeline** — event log with auto-refresh every 10s, manual refresh, plugin rescan

### Notes Tab
- **Operator Notes** — free-text session notes persisted in localStorage
- **Checklist** — pre-defined operator checklist with checkboxes
- **Skills Browser** — browse all installed skills (enabled/disabled split)

### Sidebar Slot
Registers a telemetry sidebar widget for themes with `layoutVariant: cockpit`. Shows gateway status, health bar, and active sessions without opening the full plugin page.

## Installation

Copy `dist/index.js` to your Hermes plugins directory:
```bash
cp dist/index.js ~/.hermes/plugins/agent-monitor/dist/
```

Then register in your Hermes config:
```yaml
plugins:
  - name: agent-monitor
    path: plugins/agent-monitor/dist/index.js
```

Or place at any URL and load via the plugin registry API.

## API Endpoints Used

- `GET /api/status` — gateway status
- `GET /api/sessions` — session list
- `GET /api/analytics/usage` — usage analytics
- `GET /api/cron` — cron jobs
- `GET /api/skills` — skill list
- `GET /api/config` — runtime config
- `GET /api/config/raw` — raw YAML config
- `POST /api/gateway/restart` — restart gateway
- `POST /api/dashboard/plugins/rescan` — rescan plugins

## Dependencies

Requires Hermes Agent with Plugin SDK (`window.__HERMES_PLUGIN_SDK__` and `window.__HERMES_PLUGINS__`). Tested with Hermes Agent v1.4+.

## License

MIT — Nous Research / Hermes Agent

## Changelog

### v3 (Apr 2026)
- **Sidebar slot** — registers `sidebar` slot for cockpit themes
- **Shared state** — status/sessions/analytics/cron fetched once at page level
- **Auto-refresh** — Activity Timeline auto-checks every 10s
- **Gateway restart** — one-click restart button in header
- **Count-up animation** — health score animates on load
- **HealthRadar fix** — now receives live status data (was hardcoded null in v2)
- **Error propagation** — ConfigCard shows fetch errors instead of silently failing
