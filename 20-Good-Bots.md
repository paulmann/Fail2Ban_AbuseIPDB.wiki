# Good bots

> **A ban can be lifted. An AbuseIPDB report cannot be deleted.** This page answers one
> question with measurements, not intentions: *does this project block search engines
> and AI crawlers?* — and what stops a mistaken ban from becoming a public accusation.

Measured on the three production hosts on 2026-11-01 with
`tools/audit-good-bots.sh` (read-only; it changes nothing).

---

## The short answer

| Host | fail2ban | Jails | Banned now | Crawler requests / 7 days | 403 | 429 |
|---|---|---|---|---|---|---|
| `vps-176-99-5-35` | 1.1.0 | 10 (sshd, exim ×2, nginx ×4, proftpd, bwo-auth, recidive) | 329 | 5,404 | **0** | **0** |
| `hp-debian` (192.168.31.31) | 1.0.2 | 2 (sshd, recidive) | 1 | 228 | **0** | **0** |
| `vpn-exit-de-web` (199.195.197.95) | 1.1.0 | 2 (sshd, recidive) | 1 | 14 | **0** | **0** |

* No banned address on any host reverse-resolves to a crawler domain.
* Of 5,646 requests carrying a known bot user-agent (Googlebot, Bingbot, GPTBot,
  OAI-SearchBot, ChatGPT-User, ClaudeBot, Applebot, Amazonbot, YandexBot, CCBot,
  PerplexityBot, Bytespider, DuckDuckBot, cohere-ai, meta-externalagent) **not one**
  received 403 or 429 — nginx never refuses them, so `nginx-forbidden` has nothing to
  ban on.

What the bots actually get (5.35, 7 days):

| Bot | Requests | 2xx/3xx | 503 | other 4xx |
|---|---|---|---|---|
| Amazonbot | 1 504 | 1 474 | 5 | 25 |
| ClaudeBot | 1 106 | 1 089 | 2 | 15 |
| Googlebot | 676 | 578 | 3 | 95 |
| GPTBot | 616 | 581 | 3 | 32 |
| meta-externalagent | 381 | 278 | 0 | 103 |
| Applebot | 305 | 283 | 3 | 19 |
| Bytespider | 236 | 217 | 3 | 16 |
| YandexBot | 206 | 188 | 0 | 18 |
| OAI-SearchBot | 193 | 165 | 5 | 23 |
| PerplexityBot | 82 | 63 | 7 | 12 |

The 4xx are 404/410 for URLs that no longer exist — normal for a crawler. The **503s are
rate limits**: `limit_req` answers a throttled request with 503, not 403. Not a ban, not
fail2ban, but it is what a crawler reads as "slow down" — 39 responses in a week.

---

## Why nothing is blocked today, and what could change it

The filters are **path-based**, never user-agent based: `nginx-attack-scan` matches
`/.env`, `/.git/`, `phpmyadmin`, `/actuator`; `nginx-wp-login` matches
`POST wp-login.php`; `nginx-php-probe` matches `Primary script unknown`. A crawler
asking for real pages matches nothing. No jail here reads `User-Agent`, and nginx has no
user-agent rules either.

The one jail that *could* ban a crawler is **`nginx-forbidden`**: it fires on
`access forbidden by rule` (403) ten times an hour. A site that adds a `deny` rule for a
path Google still follows would feed it. Zero 403 for bots in a week — but it is one
config change away.

Escalation makes a mistake expensive: on 5.35 `bantime.increment = true`, `factor = 2`,
`maxtime = 12w`, plus `recidive` at 4 weeks. A crawler that trips a jail five times is
banned for months.

---

## Two layers of protection (1.6.0+)

### 1. The firewall skips the crawler networks

On 5.35 the published crawler CIDRs are merged into the existing `[DEFAULT] ignoreip`
(22 entries added to the 35 that were already there — the Cloudflare ranges and the
management addresses stay untouched). Applied with `tools/fail2ban-ignore-good-bots.sh`:
backup, `fail2ban-client -t` validation, restart, verification.

Only **narrow, crawler-specific** networks: `66.249.64.0/19`, `192.178.4.0/23`,
`192.178.6.0/23` and the GPTBot `/24`s and `/25`s. Deliberately absent: `34.0.0.0/8`,
`35.0.0.0/8`, `20.0.0.0/8`, `17.0.0.0/8` — those are whole clouds, and a scraper renting
a GCP VM must still be bannable.

### 2. The reporter never names a crawler

Before a report is built, the address is checked twice:

1. **published ranges** — generated from the publishers' own JSON into
   `crawler_ranges.py`, each list carrying its `creationTime`:

   | List | Ranges | Published |
   |---|---|---|
   | Googlebot / InspectionTool / AdsBot / Storebot | 317 | 2026-10-30 |
   | GPTBot | 18 | 2026-09-22 |
   | OAI-SearchBot | 39 | 2026-01-02 |
   | ChatGPT-User | 235 | 2026-10-27 |

2. **reverse DNS with forward confirmation** — `crawl-…googlebot.com`,
   `msnbot-….search.msn.com`, `*.yandex.com|ru|net`, `*.applebot.apple.com`,
   `*.amazonbot.amazon`, `*.commoncrawl.org`, `*.bytedance.com`, `*.perplexity.ai`. The
   name counts only when it resolves **back** to the same address — the check Google and
   Bing document.

A match means no API call: the event is finished locally, the skip is logged, counted
(`crawlers_skipped`) and exported (`abuseipdb_reporter_last_run_crawlers_skipped`), with a
Zabbix trigger — because a skipped crawler means **a jail rule is wrong**.

```bash
abuseipdb-report --crawler-status              # lists loaded, publisher dates
abuseipdb-report --crawler-check 66.249.66.5   # crawler (published google range)
abuseipdb-report --crawler-check 157.55.39.10  # crawler (verified: Bingbot (msnbot-…))
abuseipdb-report --crawler-check 8.8.8.8       # not a crawler (exit 1)
```

### What these layers deliberately do not do

* **No user-agent trust.** Anybody can send `Googlebot`. Address checks only.
* **No broad ranges.** Apple publishes none and its crawler lives in `17.0.0.0/8`;
  whitelisting that would whitelist a cloud, so Apple is verified by reverse DNS instead.
* **No claim about ClaudeBot.** Anthropic publishes neither a range nor a resolvable
  crawler name, so it cannot be recognised by address. The audit tool still sees it by
  user-agent, and this page says so instead of implying coverage.
* **No free pass for a spoofer.** The rail protects the *report*, not the firewall: an
  attacker using a crawler name is still banned and blocked, just not named in AbuseIPDB
  under that identity.

---

## Repeating the check

```bash
scp tools/audit-good-bots.sh host:/tmp/ && ssh host 'bash /tmp/audit-good-bots.sh 7'
```

Prints the jail list, a crawler check for every banned address, the ignoreip coverage, the
per-bot status matrix over the access logs, and any nginx rule that can target a crawler.
Read-only; run it after changing a jail, a `deny` rule or a rate limit.

**See also:** [Multi-Host Coordination](18-Multi-Host-Coordination) ·
[Monitoring and Zabbix](19-Monitoring-and-Zabbix) · [Troubleshooting](15-Troubleshooting)
