# FAQ

*Short answers. Follow the links for details.*

---

**Does this replace the fail2ban action?**
No. It **adds** a second action (`abuseipdb-async`) next to your normal firewall action. The ban
itself is unchanged; only a queue row is written.

**Where is the API key?**
`/etc/abuseipdb/.abuseipdb.key`, mode 600. Not in `reporter.conf`, not in the code, not in
releases, not in git. See [API Key Management](05-API-Key-Management).

**What happens on the very first run if I have no key?**
On a terminal the installer or `abuseipdb-report --setup` asks once and saves the key. Under
systemd/cron it logs a clear error and exits 2 — it never hangs. See
[Getting Started](02-Getting-Started).

**Will an update overwrite my key?**
No. The key file is not part of the release archive; the installer keeps an existing key file
untouched, and the updater snapshots/restores it if the installer fails.

**Does the updater install updates automatically?**
No. `abuseipdb-upgrade --upgrade` is explicit. The optional timer only runs `--check` and never
installs. See [Self-Update](06-Self-Update).

**What exactly is reported?**
The banned IP, jail, ban counters/time, generic attack patterns, and (for web jails) the
attacker's own request URLs. No attempted usernames, no mail content, no client domains.
See [Report Anatomy](07-Report-Anatomy).

**Can I disable the project credit in reports?**
Yes: `[report] attribution = no`, or replace `attribution_text` with your own line.

**Does it slow down bans?**
The extra action writes one SQLite row (~0.1 s). No network calls happen in the ban path.

**What if AbuseIPDB is down?**
Events stay queued; retries happen every 16 minutes. Nothing is lost, and bans are unaffected.

**What about the 1000/day limit?**
The worker caps at 900 reports/day and 25 per run, 20 minutes per IP. 429s are handled as normal
deferrals. See [Report Anatomy](07-Report-Anatomy#api-call).

**Does it support IPv6?**
Yes — addresses are validated with Python's `ipaddress`, fail2ban `<HOST>` matches IPv6, and the
reporter stores/sends it unchanged. Add IPv6 ranges to `[ignore] ranges` and `ignoreip`.

**Can I use it without systemd?**
Yes: `install.sh --cron`. The worker keeps its own per-IP throttle, so the schedule difference
does not cause duplicate reports. See [Getting Started](02-Getting-Started#schedule-systemd-timer-vs-cron).

**Can I run it on several servers?**
Yes, in two ways. Independently: each server has its own queue and key file, and per-host keys
make revocation easier. Or **coordinated**: `mode = leader` on one node and `mode = follower` on
the others means only the leader spends the account budget, bans travel between nodes and a
report is never sent twice. See [Multi-Host Coordination](18-Multi-Host-Coordination).

**What happens if the leader dies?**
Nothing automatic by default: followers keep queueing, and the documented manual procedure is
to move the key and switch the mode. If you want it automatic, `failover = witness` on a third
host plus `mode = auto` gives a time-limited lease - the lease holder reports, everybody else
waits, and an expired lease means follower, so a lost arbiter cannot create two leaders.

**Will it ever report Googlebot or GPTBot?**
Not while `never_report_crawlers = yes` (the default). An address in a published crawler range,
or one whose reverse DNS - confirmed forward - says Googlebot, Bingbot, Yandex, Applebot,
Amazonbot or CCBot, is finished locally and never reaches the API. A ban can be lifted; a
report cannot be deleted, so the rail is deliberately on. A skip shows up as
`crawlers_skipped` and as a Zabbix trigger, because it means a fail2ban rule banned a good bot.
See [Good Bots](20-Good-Bots).

**How do I monitor it without Zabbix?**
`abuseipdb-report --metrics` prints a Prometheus document, every run writes `metrics.prom` and
`metrics.json`, and `--metric <name>` prints one value for a cron check. With Zabbix, the
repository ships a ready template (22 items, 9 triggers, one service per server):
[Monitoring and Zabbix](19-Monitoring-and-Zabbix).

**How do I see what would be sent before it is sent?**
`/usr/local/sbin/abuseipdb-report --dry-run` prints the JSON payloads without calling the API.

**AbuseIPDB shows "Time of submission is different" on my report. Is something wrong?**
No. The action never calls the network - it writes a queue row, and the worker reports on the
next timer tick - so the incident time we send is up to 16 minutes older than the moment the
report is stored, and AbuseIPDB marks that difference. Measured on a real report: 13 min 15 s,
with a median of 795 s over 25 consecutive reports. The report is accepted and counts normally.
We keep the incident time on purpose (sending the submission time would misdate the attack and
contradict the comment). The marker only means trouble if it shows a time *earlier* than the
incident - then the host clock or fail2ban's database is ahead. Full analysis:
[Troubleshooting §15](15-Troubleshooting#15-abuseipdb-reports-a-different-submission-time).

**How do I check whether my report reached AbuseIPDB?**
Use the check API with `-d verbose` and look for your comment/marker in `reports[]`; see
[Verification](11-Fail2Ban-Verification-and-Rollback#step-10-confirm-on-abuseipdb).

**What if GitHub is blocked on the server?**
Use `--manifest-url` with a mirror, or install release archives manually. The reporter itself
does not need GitHub.

**Does the installer change my fail2ban thresholds?**
No. It only adds the action snippet and attaches it to the jails you name. Existing
`maxretry/findtime/bantime` stay untouched. See [Fundamentals](08-Fail2Ban-Fundamentals).

**Why does a web jail ban all ports?**
Because the jail has no `port`; fail2ban's default is `0:65535`. Set `port = 80,443`. This was
measured in production. See [Web Protection](09-Fail2Ban-Web-Protection).

**Why does `fail2ban-regex` show 0 matches?**
Wrong log path/format, or the regex expects the timestamp — fail2ban strips the date before
matching. See [Fundamentals](08-Fail2Ban-Fundamentals#filters-failregex-essentials).

**Can I test a ban with my own IP?**
No. Manual `banip` bypasses `ignoreip`, and a wrong jail/port scope can lock you out. Use a
documentation IP or a real attacker IP from logs. See [Verification](11-Fail2Ban-Verification-and-Rollback).

**How do I uninstall but keep data?**
`sudo ./install.sh --uninstall` keeps config, queue and key. `--purge` deletes them.

**Where are the tests?**
`tests/` (250 unit tests), plus CI on Python 3.9–3.13, shellcheck and staged
install/uninstall. See [Development & Testing](17-Development-and-Testing).

**Is it really dependency-free?**
Yes — Python standard library only (`urllib`, `sqlite3`, `ipaddress`, `tarfile`, ...). No pip
packages, no venv, no daemons.

**What license?**
MIT. See [LICENSE](https://github.com/paulmann/Fail2Ban_AbuseIPDB/blob/main/LICENSE).

---

**Next:** [Troubleshooting](15-Troubleshooting) · [Development & Testing](17-Development-and-Testing) · [Home](Home)