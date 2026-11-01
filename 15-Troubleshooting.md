# Troubleshooting

*Diagnosis → action → verification. Every recipe here was either reproduced on a test host or follows directly from the code's error messages.*

---

## Quick triage

| Symptom | Jump to |
|---|---|
| `install.sh` aborts | [§1](#1-installation-fails) |
| `fail2ban-client -t` fails | [§2](#2-fail2ban-configuration-test-fails) |
| jail is active but reports nothing | [§3](#3-jail-active-no-reports-queued) |
| bans appear but no AbuseIPDB reports | [§4](#4-reports-are-missing) |
| HTTP 401 | [§5](#5-http-401-invalid-key) |
| HTTP 429 | [§6](#6-http-429-rate-limits) |
| HTTP 400/422 | [§7](#7-http-400422-invalid-report) |
| AbuseIPDB marks the report time as "different" | [§15](#15-abuseipdb-reports-a-different-submission-time) |
| queue grows and never drains | [§8](#8-queue-grows-and-never-drains) |
| timer does not run | [§9](#9-timer-or-cron-does-not-run) |
| key prompt under systemd | [§10](#10-key-prompt-errors-under-systemd) |
| updater refuses to update | [§11](#11-self-update-problems) |
| false positives / lockout | [§12](#12-false-positives-and-lockout) |
| disk/log growth | [§13](#13-log-and-disk-growth) |
| need to undo everything | [§14](#14-full-rollback) |

---

## 1. Installation fails

**Diagnosis.** The installer prints the failing step and exits non-zero; backups are in
`/var/backups/fail2ban-abuseipdb/pristine-<ts>/`.

| Error | Cause | Action |
|---|---|---|
| `requires root` | not sudo | `sudo ./install.sh ...` |
| `python3 >= 3.9 required` | old interpreter | install a newer Python (project is stdlib-only) |
| `fail2ban-client not found` | fail2ban missing | install fail2ban first |
| `no API key: pass --api-key ...` | non-interactive run without key | pass the key or run on a terminal |
| `fail2ban configuration test failed` | the action/jail snippet broke config | installer restores backup; run `fail2ban-client -t`, read the error |
| `could not write ...` | permissions/SELinux | run as root; check `ls -l` on the path |

The installer never restarts fail2ban after a failed `-t`: if it aborted, the running
configuration is unchanged.

## 2. Fail2ban configuration test fails

```bash
fail2ban-client -t
```

Read the last lines — they name the file and the bad option. Common causes:

* a jail file with a key outside any section;
* `filter = name` with no `/etc/fail2ban/filter.d/name.conf`;
* duplicated keys in the same file (`api_key` twice, etc.);
* invalid `action` syntax in a hand-edited `50-abuseipdb-reporter.local`.

**Action:** restore `/etc/fail2ban` from your backup (or from
`/var/backups/fail2ban-abuseipdb/pristine-<ts>/`), fix, `fail2ban-client -t`, then
`systemctl restart fail2ban`.

## 3. Jail active, no reports queued

```bash
fail2ban-client get <jail> actions     # is abuseipdb-async attached?
fail2ban-client status <jail>          # Currently failed / Total failed / banned
```

* `abuseipdb-async` missing → re-run the installer with `--jails "<list>"` and restart.
* `Currently failed` grows but `Currently banned = 0` → threshold not reached or `ignoreip`.
* `Currently banned > 0` and the queue is empty → check
  `/var/log/abuseipdb-reporter.log` for `enqueue: ERROR` (invalid IP, skip_jails, DB permissions).

```bash
grep -i enqueue /var/log/abuseipdb-reporter.log | tail -20
/usr/local/sbin/abuseipdb-report --stats
```

## 4. Reports are missing

The pipeline: ban → action → queue → worker → API. Find the first broken link:

```bash
# action attached?
fail2ban-client get <jail> actions
# queue receives?
/usr/local/sbin/abuseipdb-report --stats
# worker runs?
systemctl start abuseipdb-report; tail -n 30 /var/log/abuseipdb-reporter.log
# key valid?
/usr/local/sbin/abuseipdb-report --key-status
/usr/local/sbin/abuseipdb-report --check-key
```

The log line to look for is `reported ip=... -> 200`. If it is `-> 429`, see §6. If there is no
`run start` line at all, the timer/cron is not running (§9).

## 5. HTTP 401: invalid key

* key file empty, wrong content (extra spaces/newlines are stripped, but a wrong key is a wrong key);
* key revoked in the AbuseIPDB account;
* config still pointing at a legacy key that was rotated.

```bash
/usr/local/sbin/abuseipdb-report --key-status
/usr/local/sbin/abuseipdb-report --check-key
```

Fix: rewrite `/etc/abuseipdb/.abuseipdb.key` atomically (mode 600) and run `--check-key`.
The worker stops on 401 and retries on the next tick — the queue is not lost.

## 6. HTTP 429: rate limits

Two distinct cases:

| Response text | Meaning | Behaviour |
|---|---|---|
| `once in 15 minutes` | same IP reported too recently | event stays pending; retried after the 20-minute throttle |
| daily/global limit | 1000/day plan exhausted | run stops; retries the next day |

Check the counters:

```bash
/usr/local/sbin/abuseipdb-report --stats         # reports today
grep -c '" -> 429' /var/log/abuseipdb-reporter.log
```

This is **normal** under heavy attack. To reduce pressure: lower `max_reports_per_day`,
raise `min_interval_ip` (never below 900 s), or add noisy-but-low-value jails to `skip_jails`.

## 7. HTTP 400/422: invalid report

Usually an invalid timestamp or a comment over the API limit. The reporter truncates to
`comment_max_bytes` (1000), so 422 is rare. Inspect the exact payload:

```bash
/usr/local/sbin/abuseipdb-report --dry-run
```

Open an issue with the payload (mask the API key if it somehow appears — it should not) and the
log line. Events are marked invalid (`reported = 2`) and never retried.

## 8. Queue grows and never drains

```bash
/usr/local/sbin/abuseipdb-report --stats
tail -n 100 /var/log/abuseipdb-reporter.log
systemctl status abuseipdb-report.timer
```

| Cause | Evidence | Fix |
|---|---|---|
| worker blocked by lock | log `another instance is running` repeatedly | check for a stuck process; remove a stale lock only after confirming |
| API unreachable | timeouts, 5xx | restore egress; queue drains automatically |
| 401 | repeated 401 | fix the key |
| daily budget hit | `today=900` | wait or raise the plan |
| events marked gave up | `gave up (3)` > 0 | inspect the error, then reset those rows if appropriate |
| DB permissions | `unable to open database` | `chown root:root /var/lib/abuseipdb`, mode 700 |

## 9. Timer or cron does not run

```bash
systemctl list-timers abuseipdb-report.timer
systemctl status abuseipdb-report.timer
systemctl status abuseipdb-report.service
journalctl -u abuseipdb-report --since "-1 hour"
cat /etc/cron.d/abuseipdb-reporter
grep CRON /var/log/syslog | tail
```

The unit may fail if `/usr/bin/python3` was removed/upgraded, the config is unreadable, or the
lock directory is not writable. Run the worker manually to see the real error:

```bash
/usr/local/sbin/abuseipdb-report
```

## 10. Key prompt errors under systemd

Under systemd there is no terminal: the worker exits with code 2 and logs
`No AbuseIPDB API key found...`. Create the key once:

```bash
sudo /usr/local/sbin/abuseipdb-report --setup     # on a terminal
# or
install -m 600 /dev/stdin /etc/abuseipdb/.abuseipdb.key <<< "KEY"
```

## 11. Self-update problems

| Error | Cause | Fix |
|---|---|---|
| `cannot fetch update manifest` | no egress to raw.githubusercontent.com | allow HTTPS or use `--manifest-url` mirror |
| `checksum mismatch` | corrupted download / wrong manifest | retry; if it persists, report a security issue — do not bypass |
| `refusing to update: no sha256` | broken manifest | wait for a fixed release |
| `unsafe path in archive` | tampered/broken archive | abort; report |
| `installer failed` | see §1; key was restored by the updater | inspect installer output |
| `--upgrade must run as root` | no sudo | `sudo abuseipdb-upgrade --upgrade` |
| exit 10 from `--check` | update available, not an error | run `--upgrade` |

## 12. False positives and lockout

If you banned yourself or a legitimate client:

```bash
fail2ban-client set <jail> unbanip <addr>
# if SSH is lost, use the provider console / out-of-band access
```

Then fix the cause:

* add the address to `ignoreip` in `jail.d/99-whitelist.local`;
* narrow the filter (see [Verification](11-Fail2Ban-Verification-and-Rollback));
* raise `maxretry` for the jail;
* check `port` scope: a web jail without `port` bans all ports.

Remember: `fail2ban-client set ... banip` bypasses `ignoreip` — manual tests are the usual cause.

## 13. Log and disk growth

```bash
ls -lh /var/log/abuseipdb-reporter.log /var/lib/abuseipdb/
logrotate -d /etc/logrotate.d/abuseipdb-reporter
```

* log rotation is installed by `install.sh`; if the file grows unbounded, check that logrotate
  runs (`/var/lib/logrotate/status`);
* the SQLite DB is bounded by `retention_days` (default 30); `--stats` shows the journal size;
* `/var/backups/fail2ban-abuseipdb/` grows per install — prune old pristine directories manually.

## 14. Full rollback

```bash
# stop reporting and remove the action/code; keep config, queue, key
sudo /path/to/Fail2Ban_AbuseIPDB/install.sh --uninstall
# destroy everything (including the key)
sudo /path/to/Fail2Ban_AbuseIPDB/install.sh --uninstall --purge
```

Uninstall restores files that existed before the first installation and restarts fail2ban.
For fail2ban-only rollback see [§2](#2-fail2ban-configuration-test-fails).

---

## 15. AbuseIPDB reports a different submission time

**Symptom.** In the reports table the incident-time cell carries a yellow marker:

> Time of submission is different. This report was submitted at: 2026-11-01 14:51:57

The report itself was accepted (`200`); comment, categories and score are correct.

**What the cell contains.** Three values, not one: the `datetime` attribute holds the
incident time in **UTC**, the visible text is the same instant in **your account time
zone**, and the tooltip is the moment AbuseIPDB actually stored the report (also UTC).
Measured on a real report (id `2093973352`, `35.235.113.173`, jail `nginx-attack-scan`):

| Value | Time |
|---|---|
| ban - `enqueue:` in the log, the `timestamp` we sent | `2026-11-01 17:38:42 MSK` = `14:38:42 UTC` |
| stored - `reported ip=...` in the log, and the tooltip | `2026-11-01 17:51:57 MSK` = `14:51:57 UTC` |
| difference | 13 min 15 s |

**Why it happens.** The ban path never touches the network: the fail2ban action writes one
SQLite row (about 0.1 s), and the worker calls the API on a later timer tick. With the
default `OnUnitActiveSec=16min` the gap is anything up to 16 minutes. Measured over the
last 25 reports of one production host: median **795 s**, maximum **959 s**, and only 4 of
25 under a minute - a ban that happens to land on a tick is reported immediately and shows
no marker. The upstream `abuseipdb.conf` action reports inline, which is why people who use
it never see this; every queued reporter does.

**It is not a defect.** The report counts, the time inside the comment (`Observed: ...`)
matches the `timestamp` field, and events older than 23 hours are sent as "now" so a stale
backlog cannot be published as a historical incident.

**Decision (2026-11-01): keep the incident time.** The alternative - sending the submission
time so the marker disappears - was rejected: the report would then claim the attack
happened when it did not, and it would contradict the `Observed:` line of its own comment.
The 16-minute timer was left unchanged as well; it exists to keep bans cheap, and the
marker is cosmetic.

**Verify the pairing on any host.** This prints the real lag for the last reports:

```bash
python3 - <<'PY'
import re, datetime
enq, sent = {}, []
for line in open('/var/log/abuseipdb-reporter.log', errors='replace'):
    m = re.match(r'(\S+) enqueue: ip=(\S+) jail', line)
    if m:
        enq.setdefault(m.group(2), []).append(m.group(1)); continue
    m = re.match(r'(\S+) reported ip=(\S+)', line)
    if m:
        sent.append((m.group(1), m.group(2)))
def p(s): return datetime.datetime.strptime(s[:19], '%Y-%m-%dT%H:%M:%S')
lags = []
for when, ip in sent[-25:]:
    earlier = [t for t in enq.get(ip, []) if p(t) <= p(when)]
    if earlier:
        lags.append((p(when) - p(max(earlier))).total_seconds())
lags.sort()
if lags:
    print('compared %d reports, lag sec: min %.0f median %.0f max %.0f'
          % (len(lags), lags[0], lags[len(lags)//2], lags[-1]))
PY
```

A lag that never exceeds the timer interval is the expected picture.

**When it IS a bug: the tooltip is EARLIER than the incident time.** That means we sent a
`timestamp` in the future, and AbuseIPDB will store a report for an event that has not
happened yet. Causes, in order of likelihood:

| Check | What a wrong value means |
|---|---|
| the host clock | `date -u` behind your watch: every ban is already "in the future" |
| the newest row of fail2ban's own database | its rows are ahead of `date -u`: the database was restored from another host, or the clock was wrong when they were written |
| the log pairing | the `timestamp` field and the comment disagree: the comment was built from a different event |

```bash
date -u
# newest ban fail2ban knows about, in UTC - the sqlite3 CLI is often absent, the module is not
python3 -c "import sqlite3,datetime;db=sqlite3.connect('file:/var/lib/fail2ban/fail2ban.sqlite3?mode=ro',uri=True);print(datetime.datetime.fromtimestamp(db.execute('SELECT MAX(timeofban) FROM bips').fetchone()[0], datetime.timezone.utc))"
```

Healthy looks like this (measured on 5.35 on 2026-11-01 - both values UTC, roughly a timer
interval apart):

```
now utc: 2026-11-01T15:49:30+00:00
newest ban in fail2ban.sqlite3: 2026-11-01T15:36:09+00:00
```

Fix the clock (or wait for the ticks to pass), then let the queue drain. Do **not** "fix"
this by rounding the timestamp, by switching the host time zone, or by editing rows in the
queue: a timezone mistake looks different - if the offset were wrong, the UTC attribute
would read `17:38:42` instead of `14:38:42`.

## Monitoring and coordination symptoms (1.5.x)

| Symptom | Likely cause | Action |
|---|---|---|
| Zabbix item `ZBX_NOTSUPPORTED` | the agent cannot run the CLI | `sudo -u zabbix zabbix_agentd -t 'fail2ban.abuseipdb.metric[pending_events]'` |
| item returns `unsupported` as a value | `--metric` got a name the snapshot does not have | `abuseipdb-report --metric <name>` - unknown names exit 2 with a message |
| every value `0` on a busy host | the reporter never ran, so no snapshot exists | `abuseipdb-report --stats`, check the timer |
| `coord_sync_failures` climbing | wrong secret, wrong `leader_url`, network | `abuseipdb-report --coord-status` prints the leader answer or "unreachable" |
| `leader_up = 0` | the leader did not answer | check `abuseipdb-coord` on the leader and the firewall for its port |
| `lease_held = 0` on every node | nobody holds the failover lease | `abuseipdb-witness --status`; check `witness_url` and the shared secret |
| a node stays a follower in `auto` | another node holds the lease, or `witness_url` is empty | `--coord-status` prints owner, deadline and error |
| TLS handshake fails on the follower | certificate not trusted | set `tls_ca` (a self-signed certificate is its own CA) |
| `address already in use` when restarting an endpoint | an orphan process still holds the port | `ss -lntp | grep <port>`, then `kill <pid>` |
| service in Zabbix is always green | its problem tags match no trigger | run `tools/zabbix-drill.ps1` - it moves the service when matching works |
| one item `unsupported`, error `Timeout while executing a shell script` | the agent `Timeout` (3 s) was too short on a busy host | set `Timeout=10` in the agent config; the item recovers on the next poll - measured on 5.35 during a load test |

## A good bot was banned (1.6.0+)

| Symptom | Cause | Action |
|---|---|---|
| `crawlers_skipped` above zero, Zabbix "a crawler was banned" fires | a fail2ban rule banned a search/LLM crawler; the report was withheld | find the jail in `/var/log/fail2ban.log`, fix the rule (usually a `deny`/403 that `nginx-forbidden` counts), then `abuseipdb-report --crawler-check <ip>` |
| a crawler is banned and the rail is off | `never_report_crawlers = no` | turn it back on; a report cannot be deleted |
| a crawler gets 503 in the access log | `limit_req`, not fail2ban | raise the zone rate or exclude the path; 503 only throttles, it never bans |

---

**Next:** [FAQ](16-FAQ) · [Verification & Rollback](11-Fail2Ban-Verification-and-Rollback) · [Agent prompts: operations](14-Agent-Prompts-Operations-and-Audit)
