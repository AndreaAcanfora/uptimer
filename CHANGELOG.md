# Changelog

## 0.2.1 (2026-12-11)

- Heartbeat failure causes taken from long output lines are cut on a character boundary instead of in the middle of a multi-byte character.
- Heartbeat checks: runs that start and never finish while a check is down are dropped after the grace time. They piled up in memory, and once the job was fixed they brought the check down again with a stale "did not finish" alert.
- Dependencies: modernc.org/sqlite 1.64.0, openheartbeat 0.3.1, golang.org/x/sys 0.51.0.
- Release binaries are built with Go 1.27.5 (`toolchain` in go.mod), which fixes five standard library vulnerabilities reachable from uptimer (net/http, encoding/json: GO-2026-6859, GO-2026-7038, GO-2026-7049, GO-2026-7051, GO-2026-7052).

## 0.2.0 (2026-11-09)

- Heartbeat checks (`type: heartbeat`, `period`, `grace`, `heartbeat_key`): jobs report with the Open Heartbeat Protocol at `/ping/<key>/<check id>`; down on a reported failure, a missed deadline or a run that does not finish. Conforms to OHP 0.2 (run IDs are UUIDs) and passes its conformance suite.
- Open Status Document: `/api/v2/summary.json` (components, open and recent incidents, CORS, ETag) and discovery at `/.well-known/status`.

## 0.1.0 (2026-11-07)

First version.

- HTTP(S) checks (status codes, body contains, headers, method) and TCP checks.
- Down after N consecutive failures; alerts only on state changes, with downtime on recovery.
- State restored from the database on restart: no duplicate alerts during an ongoing outage.
- TLS certificate expiry warnings, at most once a day per check.
- Notifications: Telegram, Slack, Discord, JSON webhooks, SMTP email.
- Status page with 24h/7d/30d uptime, 90 daily bars, response-time chart, incidents; light and dark theme.
- JSON API, SVG status and uptime badges, health endpoint.
- YAML configuration with `${ENV}` secrets and strict validation; `init`, `check`, `run` commands.
- SQLite storage (pure Go) with automatic pruning; static binaries and a Docker image.
