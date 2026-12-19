# Changelog

## [3.0.0] — 2026-12-19
### Changed
- README and CLAUDE.md examples pin `@3`, so a future breaking release never reaches users without them choosing it
- **Requires Node.js 22 or newer** (was 20). Node 20 is past end of life, and CI only tests 22 and 24.
- Dependency floors raised to the versions CI tests: `@modelcontextprotocol/sdk` ^1.32.2, `axios` ^1.22.0; `@types/node` ^22
- GitHub Actions are pinned to commit SHAs (Dependabot keeps them updated)

### Added
- `SECURITY.md`: report vulnerabilities privately through GitHub

## [2.0.1] — 2026-11-15
### Fixed
- TLS errors from the PPDM poller now say what to do. A self-signed or untrusted certificate adds "set `PPDM_CA_FILE` to its certificate" with a link to the README; a CA file that doesn't match, a host name mismatch and an expired certificate each get their own hint
- The npm page now shows the "Upgrading from 1.x" note and version-pinned setup examples

## [2.0.0] — 2026-11-15
### Security
- **The PPDM poller now verifies TLS certificates.** Before, verification was always off, so the PPDM credentials sent at login could be intercepted on the network (CodeQL `js/disabling-certificate-validation`)

### Action required
A PPDM with a self-signed certificate will refuse the poller's connection after upgrading until you set `PPDM_CA_FILE` to PPDM's CA or self-signed certificate (PEM). The README shows how to fetch it. There is deliberately no option to turn verification off

### Added
- `src/tls.ts` builds the HTTPS agent. An unreadable CA file stops with a clear error instead of falling back to insecure
- 6 tests running the real poller against a local HTTPS server with a self-signed certificate (generated per run): refused by default with no credentials sent, runs with the right CA file, refused with the wrong one, no bypass via `PPDM_TLS_INSECURE`

## [1.3.4] — 2026-11-11
### Changed
- `dotenv` 16 → 18. Its "injected env" message now goes to stderr, so it can't corrupt the MCP protocol on stdout (verified with a stdio handshake)
- `@modelcontextprotocol/sdk` 1.32.1 → 1.32.2, `axios` 1.20.0 → 1.21.0, `zod` 4.6.6 → 4.6.7, `tsx` 4.22.4 → 4.23.15
- `npm audit`: 0 vulnerabilities

## [1.3.3] — 2026-11-07
### Security
- `follow-redirects` → 1.16.2 (via `axios`): array-form headers could bypass credential stripping on cross-origin redirects
- `nodemailer` → 10.3.1 (address-group parsing), `body-parser` → 2.4.0 (DoS), `@hono/node-server` → 2.1.6, `fast-uri` → 3.1.9, `ip-address` → 10.7.6
- `npm audit`: 0 vulnerabilities

## [1.3.2] — 2026-10-12
### Changed
- npm package description now covers PagerDuty, email, SLA and storage checks (it still said "Slack or Teams")
- Added `CONTRIBUTING.md` and a bug-report issue template

## [1.3.1] — 2026-10-12
### Changed
- Published on npm: install with `npm install -g ppdm-alert-bot` or run with `npx ppdm-alert-bot`; README and CLAUDE.md now use the npm package
- Releases publish automatically to npm from GitHub releases via trusted publishing, with signed provenance

## [1.3.0] — 2026-10-12
### Fixed
- `check_sla_now` now runs a real SLA check and lists the breached assets; it previously only replied that a check had run
- `ALERT_FAILED_JOBS=false` now suppresses failed-job alerts; the setting was previously ignored
- `ALERT_STORAGE_PCT` now works: the PPDM poller warns when a storage system is above the threshold (default 85%, `off` disables)
- The PPDM poller checks every asset across all result pages; it previously stopped after the first 200
- All logging goes to stderr, so it no longer mixes with the MCP protocol on stdout
- `get_alert_config` reports every setting, including PagerDuty, email, the PPDM connection and which checks are on

### Added
- Test suite (22 tests, `npm test`) for the classifier, paging, SLA and storage rules, the poller, stdout hygiene and version reporting; CI runs it
- `zod` declared as a direct dependency (it was only available through the MCP SDK)

### Security
- `nodemailer` 6 → 10 and `npm audit fix` for `axios`, `hono`, `@hono/node-server`, `fast-uri`, `ip-address` and `qs`
- `@modelcontextprotocol/sdk` 1.29.0 → 1.32.1: the OAuth client could send credentials to an authorization server chosen by the MCP server (GHSA-6qxp-vccf-f47h)
- `proxy-addr` 2.0.7 → 2.0.8: IP spoofing via an IPv4-mapped IPv6 trust subnet (GHSA-jqcg-44mw-7w3h, critical)
- `npm audit` reports 0 vulnerabilities

### Changed
- Requires Node.js 20+ (`engines`), as `nodemailer` 10 does; CI runs on Node 22 and 24
- Added MIT `LICENSE` file (`package.json` already declared MIT)
- Added `README.md` and this changelog

## [1.2.0] — 2026-07-14
### Added
- **PagerDuty** — CRITICAL alerts are sent to PagerDuty via the Events API v2 (`PAGERDUTY_ROUTING_KEY`)
- **Email alerts** — CRITICAL and WARNING alerts are emailed over SMTP (`EMAIL_*` settings)
- **Daily digest** — a summary of the last 24 hours of alerts is emailed at `DIGEST_HOUR` UTC
- CI workflow: type check and build on every push and pull request

## [1.1.0] — 2026-07-01
### Added
- **SLA poller** — checks PPDM at startup and every `SLA_POLL_INTERVAL_MINS` (default 60) and raises a WARNING for each asset without a backup inside `SLA_WINDOW_HOURS` (default 24)
- `check_sla_now` MCP tool (4 tools in total). Note: it does not yet run a check; see the README's Known issues

## [1.0.0] — 2026-06-26
### Added
- HTTP webhook receiver (default port 4000) for PPDM job events and NetWorker save set events, with optional `X-Webhook-Secret` authentication
- Severity classification: CRITICAL, WARNING or INFO
- Slack and Microsoft Teams destinations
- MCP server with 3 tools: `send_test_alert`, `get_alert_config`, `classify_event`
