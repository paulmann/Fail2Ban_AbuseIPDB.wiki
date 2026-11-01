# Fail2Ban_AbuseIPDB Wiki

> **Asynchronous fail2ban → AbuseIPDB reporting.**
> Every ban is queued locally in SQLite and turned into a rich, evidence-backed abuse report on a schedule — without slowing down, breaking or flooding the ban path.

[![Version](https://img.shields.io/badge/version-1.6.1-blue.svg)](https://github.com/paulmann/Fail2Ban_AbuseIPDB/blob/main/CHANGELOG.md)
[![CI](https://github.com/paulmann/Fail2Ban_AbuseIPDB/actions/workflows/ci.yml/badge.svg)](https://github.com/paulmann/Fail2Ban_AbuseIPDB/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/python-3.9%2B-blue?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![Tests](https://img.shields.io/badge/tests-250%20passing-brightgreen.svg)](https://github.com/paulmann/Fail2Ban_AbuseIPDB/tree/main/tests)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/paulmann/Fail2Ban_AbuseIPDB/blob/main/LICENSE)
[![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen.svg)](https://github.com/paulmann/Fail2Ban_AbuseIPDB/blob/main/pyproject.toml)

---

## Start here

<table>
<tr>
<td width="50%" valign="top">

### 🚀 New to the project?

1. **[Why This Exists](01-Why-This-Exists)** — what is wrong with the stock `curl`-in-action recipe
2. **[Getting Started](02-Getting-Started)** — install in minutes, first report verified
3. **[Architecture](03-Architecture)** — queue, worker, evidence, key file, updater

</td>
<td width="50%" valign="top">

### 🔧 Running it daily?

1. **[Configuration Reference](04-Configuration-Reference)** — every option with defaults
2. **[API Key Management](05-API-Key-Management)** — `.abuseipdb.key`, first run, migration
3. **[Self-Update](06-Self-Update)** — `abuseipdb-upgrade`, checksums, rollback
4. **[Troubleshooting](15-Troubleshooting)** — diagnosis → action → verification
5. **[Multi-Host Coordination](18-Multi-Host-Coordination)** — several servers, one AbuseIPDB account
6. **[Monitoring and Zabbix](19-Monitoring-and-Zabbix)** — is reporting healthy on each server
7. **[Good Bots](20-Good-Bots)** — search engines and AI crawlers are never banned into a report

</td>
</tr>
<tr>
<td valign="top">

### 🛡️ Fail2Ban operator (the big part)

- **[Fail2Ban Fundamentals](08-Fail2Ban-Fundamentals)** — jails, filters, thresholds, backends
- **[Web Protection](09-Fail2Ban-Web-Protection)** — nginx scanners, WordPress, PHP probes, Cloudflare
- **[SSH, Mail, FTP](10-Fail2Ban-SSH-Mail-FTP)** — sshd, exim, dovecot, proftpd, recidive
- **[Verification & Rollback](11-Fail2Ban-Verification-and-Rollback)** — prove it works, undo safely

</td>
<td valign="top">

### 🤖 Agent prompts (copy-paste)

- **[Installation prompts](12-Agent-Prompts-Installation)** — fresh host, upgrade, migration, rollback
- **[Fail2Ban setup prompts](13-Agent-Prompts-Fail2Ban-Setup)** — audit, SSH, nginx, tuning
- **[Operations & audit prompts](14-Agent-Prompts-Operations-and-Audit)** — daily audit, missing reports, key rotation
- Generated reports: **[Report Anatomy](07-Report-Anatomy)**

</td>
</tr>
<tr>
<td valign="top">

### 📚 Reference

- **[Report Anatomy](07-Report-Anatomy)** — categories, comment, attribution, limits
- **[FAQ](16-FAQ)** — short answers
- **[Development & Testing](17-Development-and-Testing)** — tests, CI, release process
- **[Multi-Host Coordination](18-Multi-Host-Coordination)** — leader/follower roles, two-way sync (bans travel, reports never repeat), shared secret, manual failover, the rails on remote bans
- **[Monitoring and Zabbix](19-Monitoring-and-Zabbix)** — metrics, health endpoint, ready template, service tree
- **[Good Bots](20-Good-Bots)** — measured crawler status, the never-report rail, firewall ranges

</td>
<td valign="top">

### 🔗 Project links

- [⭐ Repository](https://github.com/paulmann/Fail2Ban_AbuseIPDB)
- [📦 Releases](https://github.com/paulmann/Fail2Ban_AbuseIPDB/releases)
- [🐛 Issues](https://github.com/paulmann/Fail2Ban_AbuseIPDB/issues)
- [📄 README](https://github.com/paulmann/Fail2Ban_AbuseIPDB/blob/main/README.md)
- [🔐 Security policy](https://github.com/paulmann/Fail2Ban_AbuseIPDB/blob/main/SECURITY.md)

</td>
</tr>
</table>

---

## What it is, in one paragraph

Fail2Ban already knows **who** attacked and **why**. AbuseIPDB wants a short factual report per abusive IP. The stock integration runs `curl` inside the ban action, which couples the ban, the network and the API: a slow API delays bans, a rate limit makes them fail, a restart re-reports everything, and `<matches>` (attacker-controlled log text) is interpolated into a root shell command.

This project separates the two paths. The ban stays local and instant; a small SQLite queue stores what happened; a scheduled worker (systemd timer or cron, every 16 minutes) builds the report from fail2ban's own evidence, respects AbuseIPDB limits and retries failures. The API key lives in its own file, and `abuseipdb-upgrade` can update the installation from GitHub without losing key, configuration, queue or jail list.

```
fail2ban ──► nftables ban (instant)
    └──────► abuseipdb-async action ──► SQLite queue ──► worker (16 min) ──► AbuseIPDB
                                              ▲                │
                                              └── retries ─────┘
```

## Headline features

| | |
|---|---|
| 🔌 **Any jail** | `sshd`, nginx filters, `proftpd`, `exim-*`, custom filters — the action is attached to the jails you list. |
| 🧱 **Zero dependencies** | Python standard library only; ~13 MB RSS per run; no daemons. |
| 🗄️ **Durable queue** | SQLite/WAL on disk, survives reboots and fail2ban restarts (`norestored = 1`). |
| 🚦 **Rate-limit aware** | One report per IP per 20 minutes, 900/day, 25/run — inside the free AbuseIPDB plan. |
| 🧾 **Evidence-backed comments** | Attack type, time window, ban duration, counters, patterns and the attacker's own URLs read from fail2ban's database. |
| 🔑 **Key file** | `/etc/abuseipdb/.abuseipdb.key` (mode 600), never part of config, code or release archive. |
| 👋 **First-run wizard** | No key? An interactive run asks once and saves it; systemd/cron never hangs. |
| 🔄 **Self-update** | `abuseipdb-upgrade --check/--upgrade`, SHA-256-verified release archives, key/config/queue preserved. |
| 🏢 **Several servers, one account** | Optional `leader` / `follower` roles: only one node reports, bans travel between nodes, reports never repeat. |
| 🔁 **Automatic failover (optional)** | `mode = auto` + a small witness arbiter hands a time-limited lease to exactly one node; a lost arbiter can never make two leaders. |
| 🔒 **Encrypted coordinator** | TLS and mutual TLS from the standard library - no extra package, no reverse proxy required. |
| 📊 **Monitoring built in** | `--metrics` / `--metric`, `metrics.prom` + `metrics.json`, `GET /v1/health`, and a ready Zabbix module (22 items, 9 triggers). |
| 🤖 **Polite to good bots** | An address from a published crawler range, or one verified by reverse DNS, is never reported - a ban can be lifted, a report cannot. |
| 📣 **Self-advertising footer** | Every report ends with `Reported via Fail2Ban_AbuseIPDB Monitor: …` (configurable). |
| 🧪 **Tested** | 250 unit tests, shellcheck, staged install and a real self-update in CI. |

## Requirements (short)

| | |
|---|---|
| OS | Linux with systemd (recommended) or cron |
| Python | 3.9+ (standard library only) |
| Fail2Ban | 0.10+ (tested on 1.1.0) |
| Privileges | root for installation; the worker runs as root via a hardened oneshot unit |
| Account | a free [AbuseIPDB API key](https://www.abuseipdb.com/account/api) |

Full details: **[Getting Started](02-Getting-Started)**.

## Repository map

```
Fail2Ban_AbuseIPDB/
├─ install.sh / uninstall.sh     production installer: backups, key file, state, uninstall
├─ bin/                          abuseipdb-report · abuseipdb-enqueue · abuseipdb-upgrade
├─ src/abuseipdb_reporter/       stdlib-only package (queue, reporter, evidence, keys, updater)
├─ config/reporter.conf.example  annotated configuration
├─ fail2ban/                     action.d + jail.d template
├─ systemd/ · cron/ · logrotate/ scheduling and log rotation
├─ tests/                        unit tests + mock-API integration test
├─ tools/mock_abuseipdb.py       local AbuseIPDB stand-in for tests/demos
├─ docs/                         install, configuration, architecture, updater, troubleshooting
└─ updater.json                  release manifest used by abuseipdb-upgrade
```

> **Honesty corner.** Reports are public. They contain the attacker's IP, jail, counters and (for web jails) the attacker's own request URLs; attempted usernames, mail content and client domains are deliberately excluded. The updater requires a SHA-256 checksum but trusts the manifest over HTTPS; automatic background updates are deliberately not provided. Details in **[Security](https://github.com/paulmann/Fail2Ban_AbuseIPDB/blob/main/SECURITY.md)** and **[Self-Update](06-Self-Update)**.

---

*Wiki language: English. Every command in this wiki was executed against a published release (the current one is v1.6.1) or against a staging installation on Linux hosts; measured caveats are marked where they matter.*


