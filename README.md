# AlertaVida

[![tests](https://github.com/CaioOlivieri/AlertaVida/actions/workflows/test.yml/badge.svg)](https://github.com/CaioOlivieri/AlertaVida/actions/workflows/test.yml)
[![Coverage badge](https://raw.githubusercontent.com/CaioOlivieri/AlertaVida/python-coverage-comment-action-data/badge.svg)](https://github.com/CaioOlivieri/AlertaVida/tree/python-coverage-comment-action-data)

🇧🇷 **[Leia em português](README.pt-BR.md)**

A continuous collector of Brazil's official disaster alerts (CEMADEN) and
severe-weather warnings (INMET), built to measure **how well the warning
chain anticipates a disaster**.

> **This is not an alert channel.** In an emergency, follow Defesa Civil:
> call **199** (Defesa Civil) or **193** (Bombeiros), and receive official
> alerts by SMS: text your CEP to **40199**.

## Status (as of 2026-11-24)

- Running 24/7 on a small cloud VM since 2026-11-22. **99.2 %** of 5-minute
  collection windows covered, measured as data, not estimated.
- **931** CEMADEN alerts in the archive, with CEMADEN coverage recorded since
  2026-09-28. INMET warnings collected since 2026-11-23.
- A daily open archive (CSV + static site) is generated from the backup.
  Not published yet: it waits for the data licences (see
  [Data and licences](#data-and-licences)).
- Next: the [warning-chain observatory](wiki/projects/warning-chain-observatory.md),
  an analysis of the 2026–2027 rainy season.

## What it does

```mermaid
flowchart LR
    C[CEMADEN<br/>alerts, every 5 min] --> D[Change detection]
    E[NASA EONET<br/>global events] --> D
    D --> DB[(SQLite<br/>+ transactional outbox)]
    I[INMET<br/>warnings, every 30 min] --> DB
    DB --> B[Daily backup<br/>off-host copy]
    B --> A[Open archive<br/>CSV + static site]
```

- **Alerts** (CEMADEN, NASA EONET) go through change detection: created,
  updated, resolved, reactivated. Each change is written in the same
  transaction as an outbox event.
- **INMET warnings** are stored as **context**, never as alerts. One warning
  covers up to ~3,200 municipalities, so each CEMADEN alert is annotated
  with the warnings in force in its municipality at its onset.
- **The archive** is built from the daily backup, never from the live
  database: five CSVs with a generated data dictionary, and a static
  mobile-first site.

## Engineering highlights

Every decision below has a page in the [wiki](wiki/_index.md) with the
evidence behind it.

- **Time-zone traps caught by checking the official source.** CEMADEN
  publishes naive Brasília time, and 756 stored rows were migrated once
  ([#127](wiki/decisions/cemaden-timestamps-brasilia-time.md)). INMET's JSON
  labels Brasília time with a `Z`; the official CAP message proved it
  ([#153](wiki/decisions/inmet-warnings-as-context.md)).
- **Measure before trusting the API.** EONET's `limit=500` was silently
  resolving still-open events by absence: 184 of 229 resolutions were wrong.
  The query was changed to a recency window
  ([#124](wiki/decisions/eonet-recency-window.md)).
- **No silent loss.** A transactional outbox
  ([outbox](wiki/decisions/outbox-pattern-eventbus.md)), resolution by
  inference only after consecutive absences
  ([resolution](wiki/decisions/alert-resolution-by-inference.md)), and a
  shutdown that drains an in-flight round instead of orphaning an alert.
- **Coverage as data.** A `rodadas` table records every completed
  collection round, so "no alert" can be told apart from "collector off"
  ([#158](wiki/decisions/open-archive-from-backup.md)).
- **Hardened deployment.** systemd sandboxing took the exposure score from
  8.5 to 0.5–1.2 ([#133](wiki/decisions/systemd-sandboxing.md)). Daily
  off-host backups, a restore drill
  ([#120](wiki/decisions/off-host-backup-upload.md)), and a dead-man's
  switch that alerts when the collector goes quiet
  ([#141](wiki/decisions/phase2-azure-for-students.md)).

## What was tried and dropped

Ideas that were measured and rejected are kept on record. They are part of
the result.

| Idea | Why it was dropped |
|---|---|
| Alerts to the public | The official channel exists (Defesa Civil, SMS 40199). A third party alerting carries trust and legal risk. |
| Cross-source correlation (Layer 5) | Built and run in production: 0 of 4,251 observations ever linked two sources. Frozen. |
| WeatherNext forecast as a source | A forecast grid has no event identity, and ingesting it would make the project issue its own alerts. Kept as an offline analysis input ([#68](wiki/decisions/weathernext-anticipation-not-datasource.md)). |
| Public API on the VM | Opens a port on a 1 GiB host for readers who do not exist yet. A static archive serves the same need. |

## Running

Python 3.13 and [uv](https://docs.astral.sh/uv/).

```bash
uv sync                          # install, dev dependencies included
python -m alertavida.monitor     # one collection round, printed report
python -m alertavida.scheduler   # continuous service (Ctrl+C to stop)
```

```bash
uv run pytest                     # full suite, network and sleep mocked
uv run pytest -m integration      # contract tests against the real APIs
```

Production setup (VM, systemd units, backups):
[deploy/README.md](deploy/README.md).

## Data and licences

- **CEMADEN**: the site's content is CC BY-ND 3.0 ("no derivatives"). It is
  not clear whether that covers the alert data.
- **INMET**: the warnings endpoint has no published licence. A request
  under Brazil's Access to Information Law (LAI) is in progress.
- **NASA EONET**: public API.

Until the licences are clear, the archive is generated but not published.

## Licence

Code: Apache 2.0. Copyright 2026 Caio Olivieri. See [LICENSE](LICENSE).
