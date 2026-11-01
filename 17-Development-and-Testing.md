# Development & Testing

*The project is deliberately small, dependency-free and testable. This page describes the layout, the test suite, the CI gates and the release procedure that keeps the self-updater trustworthy.*

---

## Repository layout

```
Fail2Ban_AbuseIPDB/
├─ install.sh                  production installer (backups, key file, state, fail2ban gate)
├─ uninstall.sh                compatibility shim → install.sh --uninstall
├─ bin/
│  ├─ abuseipdb-enqueue        fail2ban action helper (fast, no network)
│  ├─ abuseipdb-report         worker / CLI (--stats, --dry-run, --setup, --check-key, --status)
│  ├─ abuseipdb-upgrade        self-update CLI
│  └─ abuseipdb-coord          leader endpoint for follower nodes (opt-in)
├─ src/abuseipdb_reporter/     stdlib-only Python package
│  ├─ config.py  db.py  enqueue.py  reporter.py
│  ├─ evidence.py  comments.py  api.py  iputil.py  log.py
│  ├─ keys.py                  key resolution, key file, prompt, migration
│  ├─ updater.py               manifest, SHA-256, safe extraction, installer call
│  ├─ status.py                status.json and the Prometheus textfile
│  ├─ coordination.py          push batches, filters, shared secret
│  ├─ coord_server.py          the authenticated leader endpoint
│  └─ cli.py                   entry points
├─ config/reporter.conf.example
├─ fail2ban/action.d/abuseipdb-async.conf
├─ fail2ban/jail.d/50-...example
├─ systemd/  cron/  logrotate/
├─ tests/                      183 unit tests + integration against a mock API
├─ tools/mock_abuseipdb.py     local AbuseIPDB stand-in
├─ docs/                       INSTALL, CONFIGURATION, ARCHITECTURE, UPDATE, TROUBLESHOOTING, COORDINATION
├─ updater.json                release manifest (version, tarball URL, SHA-256)
└─ .github/workflows/ci.yml   CI matrix, integration, shellcheck, staged install
```

## Running the tests

```bash
# unit + integration-ish tests (Linux or Windows, Python 3.9+)
python3 -m unittest discover -s tests -t .

# one file
python3 -m unittest tests.test_updater -v

# integration against the local mock AbuseIPDB (Linux)
bash tests/integration/run_integration.sh

# shell
shellcheck -x install.sh uninstall.sh tests/integration/run_integration.sh
```

The suite covers:

| File | What it proves |
|---|---|
| `test_config.py` | config parsing, defaults, legacy `api_key`, ignore ranges, categories |
| `test_db.py` | schema, dedupe, state transitions, retention |
| `test_evidence.py` | fail2ban DB reading, evidence classification, PII rules |
| `test_comments.py` | comment format, truncation, attribution footer |
| `test_reporter.py` | worker loop, budgets, throttling, error handling |
| `test_api.py` | HTTP client behaviour, timeouts, error mapping |
| `test_enqueue.py` | validation, ignore rules, skip_jails, local IP refusal |
| `test_cli.py` | entry points, `--setup`, `--migrate-key`, `--key-status`, non-interactive exit 2 |
| `test_keys.py` | resolution order, atomic save/mode, prompt, migration, no-touch on resolve |
| `test_updater.py` | version compare, manifest, SHA-256, traversal rejection, key snapshot/restore |

The integration script starts `tools/mock_abuseipdb.py`, queues events, runs the worker, asserts
the API call, the report journal, the failure modes (429 / 422 / 500-then-200), the key file, and
an updater check against a local manifest.

## CI gates

`.github/workflows/ci.yml` runs on every push and PR:

| Job | What it does |
|---|---|
| `tests (3.9 … 3.13)` | unit suite on all supported Pythons |
| `integration (mock AbuseIPDB)` | end-to-end queue → report → retry |
| `shellcheck` | `install.sh`, `uninstall.sh`, integration script |
| `staged install / uninstall` | fresh install into `/tmp/stage`, key file mode 600, config has no key, action attached, re-install without `--api-key`/`--jails` keeps the key and jail list, uninstall keeps config/key, purge removes them |

A release is only published after all gates are green.

## Invariants that must not be broken

1. **stdlib only** — no third-party imports in `src/`; Python 3.9 compatible syntax.
2. **No secrets in the repository** — `*.key` is git-ignored; examples use placeholders.
3. **Key file is never overwritten by upgrades** — the installer skips an existing key file;
   the updater snapshots/restores it.
4. **No attacker-controlled text in shell commands** — the action passes only fail2ban-generated
   fields; evidence is read from SQLite and sent in a form-encoded body.
5. **Updater trusts only a checksummed archive** — missing SHA-256 is a refusal, not a warning.
6. **Fail2ban config is validated before restart** — `fail2ban-client -t` is a gate.
7. **Backups before replacement** — pristine copies + install state.
8. **No background auto-update** — the check timer must never install anything.

## Changing fail2ban integration

* action template: `fail2ban/action.d/abuseipdb-async.conf`;
* installer generates `jail.d/50-abuseipdb-reporter.local` from the jail list;
* filters are **not** shipped by the project — they are host-specific and documented in
  [Web Protection](09-Fail2Ban-Web-Protection) and [SSH, Mail, FTP](10-Fail2Ban-SSH-Mail-FTP);
* when changing the action, verify on a staging root:
  `sudo ./install.sh --root /tmp/stage --api-key ... --jails "sshd" --cron --skip-api-check --no-restart`.

## Release procedure

The release path is tag-driven: CI builds, tests, publishes to PyPI and creates the
GitHub release. Maintainer checklist: [`docs/RELEASING.md`](https://github.com/paulmann/Fail2Ban_AbuseIPDB/blob/main/docs/RELEASING.md).

1. Bump the version in `src/abuseipdb_reporter/__init__.py`, `pyproject.toml` and
   `install.sh` (`VERSION=`); the workflow fails if they disagree with the tag.
   The README badge and `AGENTS.md` header follow in the same commit.
2. Add a `CHANGELOG.md` section and `docs/release-notes-<version>.md` (the file
   becomes the release body).
3. Run the full suite, the integration script, shellcheck, `python -m build` and
   `twine check` locally/on Linux.
4. Commit, then tag `v<version>` and push the tag. `Release` does the rest:
   tarball, wheel and sdist, unit tests, upload to PyPI, GitHub release with three
   assets.
5. Copy the SHA-256 that the workflow prints in its summary into `updater.json`,
   commit and push. Since 1.4.4 the updater reads that file through
   `api.github.com/repos/<owner>/<repo>/contents/updater.json?ref=main` (media type
   `application/vnd.github.raw`) and keeps `raw.githubusercontent.com` as the
   fallback: the raw host sits behind a CDN with `max-age=300` and keeps serving the
   previous manifest for minutes, which made `--check` claim "you are running the
   latest version" right after a release. Measured on one host while a file changed
   from `0.0.2` to `0.0.3`: `raw` returned the old copy on every poll for two
   minutes, the API returned the new one from the first poll. A host still running
   1.4.3 or older may need that CDN window once.
6. Verify: download the asset and compare its SHA-256 with `updater.json`; run
   `python3 bin/abuseipdb-upgrade --check` from a checkout of the new version.
7. Optionally let one host self-update (`abuseipdb-upgrade --upgrade --yes`) and
   check `--version`, the timer and `--check-key` afterwards.

### Publishing to PyPI

Uploads use **Trusted Publishing (OIDC)** — no password and no API token is stored
in the repository or on the runner:

| Piece | Value |
|---|---|
| PyPI project | `fail2ban-abuseipdb-reporter` |
| Publisher form | owner `paulmann`, repository `Fail2Ban_AbuseIPDB`, workflow `release.yml`, environment `pypi` |
| Workflow | `.github/workflows/release.yml`, job `release`, `environment: pypi` |
| Permission | `id-token: write` **on the job** (job-level `permissions` replace the file-level block) |
| Action | `pypa/gh-action-pypi-publish@release/v1`, `packages-dir: dist/` |

The `workflow` field is the **file name**, not the `name:` key inside it, and the
environment must match the job exactly — otherwise the upload ends in
`403 invalid-publisher`. The action also attaches PEP 740 attestations, so `pip`
can verify that a file came out of this workflow. Publishing happens before the
GitHub release is created, so a failed upload never leaves a release pointing at
files that did not arrive.

Failure meanings: `403 invalid-publisher` — the form and the workflow disagree on
owner, repository, workflow file name or environment; `400 File already exists` —
that version is already on PyPI (also the harmless result of re-running the
workflow on an already published tag, which still proves the OIDC exchange works);
`Metadata is not valid` — run `python -m twine check dist/*` locally first.

Because the tarball's own copy of `updater.json` is built before the checksum is known, the
manifest inside the archive may differ from the repository manifest; the updater always reads the
**repository** manifest, so this is harmless.

## Wiki maintenance

This wiki is a separate git repository:

```bash
git clone https://github.com/paulmann/Fail2Ban_AbuseIPDB.wiki.git
# edit pages, then
git add -A && git commit -m "docs: ..." && git push
```

Pages are plain Markdown; `_Sidebar.md` is the navigation, `_Footer.md` the footer. Keep commands
in sync with the published release and mark anything unverified.

## Contributing

* small, focused pull requests; one behaviour per PR;
* a test for every change (especially key handling and updater safety);
* no secrets, no PII, no host-specific addresses in examples (use documentation ranges);
* update the docs and the wiki when the CLI or configuration changes;
* report security issues privately per [SECURITY.md](https://github.com/paulmann/Fail2Ban_AbuseIPDB/blob/main/SECURITY.md).

---

**Next:** [Home](Home) · [FAQ](16-FAQ) · [Repository](https://github.com/paulmann/Fail2Ban_AbuseIPDB)

## What the tests do not prove (and what does)

250 unit tests run without root, without network and without fail2ban. They cannot
answer three questions, and pretending otherwise is how a green build ships a broken
rollout:

| Question | What answers it |
|---|---|
| does the agent actually return a value? | `zabbix_agentd -t 'fail2ban.abuseipdb.metric[pending_events]'` as the agent user |
| does a tagged problem move the service? | `tools/zabbix-drill.ps1` (status `-1` → `4`) |
| does the arbiter behave on a real host? | `tools/verify-failover-tls.sh` |

That last script found two defects after the unit tests were green:

* the arbiter answered `404` on `/v1/health` although the documentation promised it;
* nine of twenty-one Zabbix items answered `unknown metric`, because the snapshot
  stores `accepted_total` while the template asks for `coord_accepted_total`.

Both are covered now by tests derived from the *generated* template, so the same
mismatch cannot come back silently.

Two traps when writing such a check: a fixed `sleep` after starting a server races
with the interpreter start (and the probe then talks to the *previous* instance), and
`pkill -f <name>` matches the checking shell itself when the pattern appears in its
command line. Free the port by socket owner (`ss -lntpH`) and wait for it to open and
close.

## The crawler rail and what proves it

The rail (`crawlers.py`) is two checks that must agree to be false: published ranges
(generated, dated) and reverse DNS with forward confirmation. Tests cover the suffix
matching against lookalikes (`notgooglebot.com`, `google.com.evil.net`), the forward
confirmation, the config defaults, and the reporter path:

* a queued crawler address must not reach the API and must increment
  `crawlers_skipped`;
* with the rail off it must reach the reporting path.

On a host, `tools/check-crawler-rail.sh` proves the same outside the installed
configuration:

```
66.249.66.5: crawler (published google range)
157.55.39.10: crawler (verified crawler: Bingbot (msnbot-157-55-39-10.search.msn.com))
8.8.8.8: not a crawler
dry run: skipped=1 crawlers_skipped=1
```

`tools/update_crawler_ranges.py --check` fails when the published lists moved, so a stale
range set is visible instead of silently wrong.
