# Monitoring and Zabbix

> **Answer "is ban reporting healthy on every server" from one page.** The reporter
> publishes its own state as JSON, Prometheus text and a per-value CLI call; the
> repository ships a Zabbix template, an agent key and a service tree, so nothing has
> to be written from scratch.

---

## What is published

Three views of the same snapshot, written after every reporter run:

| Artifact | Path (default) | Use |
|---|---|---|
| JSON snapshot | `/var/lib/abuseipdb/metrics.json` | `--metric <name>` reads one value from it |
| Prometheus text | `/var/lib/abuseipdb/metrics.prom` | textfile collector, `curl`, plain grep |
| Run status | `/var/lib/abuseipdb/status.json` | the older run document (`sent`, `skipped`, `stopped`) |

On demand:

```bash
abuseipdb-report --metrics                       # the whole Prometheus document
abuseipdb-report --metric pending_events         # one value, exit 2 on an unknown name
abuseipdb-report --metric coord_accepted_total   # the Prometheus name works too
curl -s http://leader:8765/v1/health             # no secret: role, mode, TLS, lease
```

`/v1/health` deliberately answers **without** the shared secret, so a monitoring host
can poll it from an untrusted network. `/v1/status` (secret required) adds the queue.
The failover arbiter serves `/v1/health` as well.

---

## The numbers

| Metric | Meaning | Watch for |
|---|---|---|
| `pending_events` | ban events waiting for a report | growing = budget spent, key broken, leader down |
| `unpushed_events` | follower: events not delivered to the leader | growing = follower cannot sync |
| `reported_cache_entries` | addresses reported by the cluster in the dedupe window | near zero on a busy cluster = sync not merging |
| `reports_today`, `max_per_day`, `budget_remaining` | the account budget | `0` remaining = nothing more today (resets 00:00 UTC) |
| `last_run_age_seconds` | seconds since the last run | above 2× the timer interval = the run stopped |
| `last_run_sent`, `last_run_skipped`, `last_run_errors` | what the last run did | one error is often a 429, a rising count is not |
| `last_run_crawlers_skipped` | addresses withheld because they are verified crawlers | above zero = a fail2ban rule banned a good bot; see [Good Bots](20-Good-Bots) |
| `coord_last_sync_age_seconds`, `coord_sync_failures` | follower: staleness and consecutive failures | sync stuck or refused |
| `leader_up` | `1` answered, `0` did not, `-1` not a follower | `0` = the follower reports nothing |
| `lease_held`, `lease_expires` | failover arbiter state | nobody holds it = nobody reports |
| `coord_accepted_total`, `coord_inserted_total`, `coord_rejected_total` | leader: what followers pushed | rejected climbing = followers send what the leader filters |
| `coord_remote_bans_total` | follower: bans applied from other nodes | 0 in a coordinated cluster means propagation is off |

---

## Zabbix module

Ships in the repository under `monitoring/zabbix/`:

| File | Purpose |
|---|---|
| `fail2ban_abuseipdb.yaml` | template: 22 items, 9 triggers, 3 macros (generated) |
| `userparameter_fail2ban_abuseipdb.conf` | agent key `fail2ban.abuseipdb.metric[*]` |
| `abuseipdb-metrics-sudoers` | lets the agent run the CLI while the snapshot stays `0600` |

Install on a monitored host:

```bash
sudo install -m 644 monitoring/zabbix/userparameter_fail2ban_abuseipdb.conf \
     /etc/zabbix/zabbix_agent2.d/                  # agent 1: /etc/zabbix/zabbix_agentd.d/
sudo install -m 0440 monitoring/zabbix/abuseipdb-metrics-sudoers /etc/sudoers.d/zabbix-abuseipdb
sudo visudo -c -q && sudo systemctl restart zabbix-agent2
sudo -u zabbix zabbix_agent2 -t 'fail2ban.abuseipdb.metric[pending_events]'
```

Or let the script do it on every host it knows
(`tools/zabbix-agent-install.ps1` handles both agent generations and their include
directories), then import the template and link it:

```powershell
pwsh -File tools/zabbix-import.ps1 -Import
pwsh -File tools/zabbix-services.ps1        # parent service + one child per server
```

### Triggers

| Trigger | Severity | Expression |
|---|---|---|
| no reporter run for 2 hours | Average | `last_run_age_seconds > {$ABUSEIPDB.RUN_STALE}` |
| last run had errors | Information | `last_run_errors > 0` |
| queue is growing | Warning | `pending_events > {$ABUSEIPDB.PENDING.MAX}` |
| daily budget exhausted | Warning | `budget_remaining = 0` |
| follower has not synced for 45 minutes | High | `coord_last_sync_age_seconds > {$ABUSEIPDB.SYNC_STALE}` |
| follower sync is failing | High | `coord_sync_failures > 2` |
| leader is unreachable | High | `leader_up = 0` |
| unpushed backlog | Average | `unpushed_events > 500` |

Macros `{$ABUSEIPDB.PENDING.MAX}` (200), `{$ABUSEIPDB.RUN_STALE}` (7200) and
`{$ABUSEIPDB.SYNC_STALE}` (2700) are template macros - override them per host.

### Services

Every trigger carries `server={HOST.HOST}` and `service=fail2ban-abuseipdb`:

```
Fail2Ban AbuseIPDB                    (worst of the children)
├── Fail2Ban AbuseIPDB / vps-a
├── Fail2Ban AbuseIPDB / hp-debian
└── Fail2Ban AbuseIPDB / vps-b
```

### Prove it works, do not assume it

A green service tree proves nothing: a service whose tags match no trigger stays green
forever. Fire one tagged problem and watch it move:

```powershell
pwsh -File tools/zabbix-drill.ps1 -HostName hp-debian
# attempt 1: problems=0 service status=-1
# attempt 2: problems=1 service status=4
# result: service matching WORKS
```

---

## Without Zabbix

```bash
# node_exporter textfile collector: nothing to configure beyond the path
#   --collector.textfile.directory=/var/lib/abuseipdb

# a cron alert in two lines
abuseipdb-report --metric coord_last_sync_age_seconds | awk '$1 > 2700 { exit 1 }' \
  || echo "abuseipdb: this follower cannot reach the leader" | mail -s alert root
```

---

## Two rules learned the hard way

* **A missing value must be visible.** The item answers `unsupported` when the CLI is
  not reachable, never `0` - a silent zero looks exactly like a healthy idle host.
* **A poll can time out on a busy host.** The agent's default `Timeout` is 3 seconds;
  during a load test one item answered `unsupported` with `Timeout while executing a
  shell script` and recovered on the next cycle. Set `Timeout=10` where the host is
  busy - a single missed poll is not worth an alert, so the "no run for 2 hours"
  trigger is the one that pages.
* **Check the name the agent asks for.** The snapshot stores `accepted_total`, the
  template asks for `coord_accepted_total`; before 1.5.2 nine of the then twenty-one items
  answered `unknown metric` because of that difference. `--metric` accepts both
  spellings now, and a test resolves every generated item name against a real
  snapshot.

---

**See also:** [Multi-Host Coordination](18-Multi-Host-Coordination) ·
[Configuration Reference](04-Configuration-Reference) ·
[Troubleshooting](15-Troubleshooting)
