status: proposal
sources: [[decisions/project-direction-2026-11]], [[decisions/inmet-warnings-as-context]], [[decisions/open-archive-from-backup]], [[decisions/weathernext-anticipation-not-datasource]], [[raw/analise-inmet-2026-11-23]], [[raw/analise-inmet-cancelamentos-2026-11-24]], `src/alertavida/acervo/exportar.py`
updated: 2026-11-30

# Warning-chain observatory — the questions

The observatory asks how well the Brazilian warning chain anticipated each
CEMADEN alert, using data AlertaVida already collects. It does **not**
improve a forecast model. It measures **agreement between forecast, warning
and alert**: whether the forecast and the warning reached the right
municipality early enough. In meteorology this is called impact-based
verification.

The three links of the chain, by how early they can speak:

| Link | Source | Scale | What it says |
|---|---|---|---|
| Forecast | WeatherNext 2, historic table (CC BY 4.0, > 48 h old) | 0.25° cell (~28 km), days ahead | "X mm of rain expected over this cell" |
| Warning | INMET, collected every 30 min since 2026-11-23T13:46Z | polygon, 589–3,206 municipalities | "dangerous weather possible in this region" |
| Alert | CEMADEN, collected every 5 min since 2026-09-28 | one municipality | "risk of flood or landslide here, now" |

## The honest limit, stated before any number

**A CEMADEN alert is not a rain measurement.** It is a risk assessment
(rain + soil + exposure), and it exists only for the municipalities CEMADEN
monitors, roughly a thousand of 5,570. So:

- a warning with no alert is **not** a false alarm. It may have rained where
  there is no risk, or over an unmonitored municipality;
- an alert with no warning is **not** a forecast error. The alert may come
  from soil already saturated by earlier rain.

Calling something a forecast *error* requires observed rain. ERA5 was
already used and validated in #69. Without it, every result below reads as
"the chain did / did not line up", never "the forecast was wrong".

## Definitions (shared by every question)

- **Alert onset `t0`** — `inicio_utc` in `alertas_cemaden.csv` (CEMADEN's
  creation time, UTC after #127). Not `detectado_utc`, which depends on the
  collector.
- **Warning in force at `t0`** — an INMET message whose municipalities
  include the alert's `codibge`, with `inicio ≤ t0 < fim`, not superseded by
  a later sequence, **and not cancelled** (see P1). This is
  `consultar_avisos_vigentes` once P1 is fixed.
- **Relevant warning** — only rain-related INMET events count (see P3).
  A "Baixa Umidade" warning over a flood alert is not anticipation.
- **Issuance time of a warning** — when it became public. Today the best
  measure is `primeira_coleta_utc` (30-min resolution, an upper bound). See
  P4.
- **Countable alert** — an alert whose `t0` falls in a period where *both*
  collectors had coverage (`cobertura.csv`), so "no warning" cannot mean
  "INMET collector off".

## The questions

Each question names who it serves, the metric and what can mislead it.

### Q1 — How many alerts had no warning? (CEMADEN, INMET)

Share of countable alerts with **no** relevant warning in force at `t0`,
broken down by `tipo_evento` (hydrological / geological), `nivel`, UF and
month.

- **Refinement Q1b (needs ERA5):** split those alerts into "heavy rain was
  observed but not warned" (a gap in the warning) and "no heavy rain
  observed" (the alert came from accumulated soil moisture, which a
  weather warning is not meant to cover). Only the first group is a gap
  in the chain.
- **Misleads if:** cancelled warnings are counted as in force (P1). That
  makes Q1 look *better* than reality.

### Q2 — How early did the warning arrive? (INMET)

For alerts with a relevant warning: distribution (median, quartiles) of
`t0 − issuance` (how long before the alert the warning was public) and of
`t0 − inicio` (how long the warning had been valid).

- **Misleads if:** the warning was issued before 2026-11-23T13:46Z. Its
  issuance is then unknown, so those alerts are excluded, not set to zero.
  Issuance has a 30-min resolution (P4).

### Q3 — How specific is a warning? (INMET)

Per warning message: of the covered municipalities **that CEMADEN
monitors**, the share that had an alert during the validity window. Also
the same share per severity.

- This is the over-warning measure. One "Tempestade / Perigo Potencial"
  covered 3,476 municipalities on 2026-11-24.
- **Blocked by P2:** without the list of monitored municipalities the
  denominator is meaningless (an unmonitored municipality can never have an
  alert).

### Q4 — Does severity mean anything? (INMET, CEMADEN)

Whether the INMET severity (Perigo Potencial / Perigo / Grande Perigo)
relates to (a) the chance that a covered monitored municipality gets an
alert (from Q3) and (b) the CEMADEN `nivel` of the alerts that happen under
it.

- **Misleads if:** read with few Grande Perigo warnings. Report counts
  next to every rate.

### Q5 — How stable are warnings? (INMET)

Rate of updates and cancellations per warning, time from issuance to
cancellation, and how many alerts happened under a warning that was
cancelled **before** the alert (the replacement may or may not cover the
same municipality).

- **Blocked by P1:** cancellations live only in the CAP feed, never in the
  JSON the collector reads.

### Q6 — Did the forecast see it before the warning? (INMET, CEMADEN)

For each countable alert: the WeatherNext 48 h accumulated precipitation at
the alert's cell for forecasts issued 1, 3, 5 and 7 days before `t0`,
compared with ERA5 for the same cell and window. Then, per alert: forecast
lead (first lead that crossed the threshold) vs warning lead (Q2).

- Extends #69 from 9 EONET events to the season's CEMADEN alerts.
- The CEMADEN coordinate is a fixed point per municipality (Round 2
  verdict, 2026-11-16), so cell lookup is by municipality. That makes it
  consistent, but large municipalities are reduced to one cell.
- **Misleads if:** read as forecast skill for floods or landslides. A
  0.25° cell sees the rain that triggers them, never the event. Mean field
  only (the ensemble costs ~190 GB per query); the threshold must be
  chosen before looking at results (P5).

### Q7 — Which alerts surprised everyone? (CEMADEN, INMET)

The list of countable alerts with no relevant warning **and** no forecast
signal at any lead, with ERA5 rain next to each. Not a rate: a short list
of cases to read one by one, with no aggregate number. This is the most
useful thing to hand to the teams that run the chain.

## Prerequisites and data gaps

| # | Gap | Blocks | Next step |
|---|---|---|---|
| P1 | **Cancelled warnings count as in force.** The JSON never shows a cancellation; the CAP `Cancel` does. Measured on 2026-11-24: 9 of 59 annotations used an already-cancelled warning ([[raw/analise-inmet-cancelamentos-2026-11-24]]). | Q1, Q2, Q5 | Fix under #153 (open): read CAP `Cancel`, or treat leaving the active list before `fim` as cancelled at the first collection that missed it. Must land before the season's data is used. |
| P2 | **No list of the municipalities CEMADEN monitors.** We only know the ones that ever had an alert. | Q3, Q4a | Find a published list; otherwise include it in the CEMADEN Fala.BR follow-up. |
| P3 | **Which INMET events count as rain-related.** | Q1, Q2, Q4 | Maintainer decision, written down before the analysis: candidate set Chuvas Intensas, Tempestade, Acumulado de Chuva. |
| P4 | **Issuance time.** The JSON has a `created_at` field that the collector does not store; its meaning and time zone have not been checked. | Q2 | Check `created_at` against the CAP `sent` of the same message. If they agree, store it. |
| P5 | **Thresholds chosen after seeing the data.** | Q1b, Q6, Q7 | Write the heavy-rain threshold (ERA5) and the forecast threshold here before the first run. The surge-watch 50 mm / 48 h fired on 24 of 31 days and does not discriminate. |
| P6 | **Volume.** On 2026-11-24: 931 CEMADEN alerts, 10 INMET warnings. | all | Collect the whole rainy season, to 2027-03-31. |

## Plan

1. **Now:** P1 (code), P3 and P5 (decisions written on this page), P2 and P4
   (look up / measure).
2. **January 2027, dry run:** Q1 and Q2 on the first ~6 weeks, to test the
   pipeline and the definitions. Not for conclusions: too few warnings.
3. **April 2027, the season:** all questions. Q6/Q1b/Q7 need the BigQuery
   historic table and ERA5 (personal ADC credential must be valid then).
4. **Output:** a short report with counts next to every rate, the limits
   above, and the Q7 case list, **sent to the CEMADEN and INMET teams**
   before or alongside any publication. Statistics and findings can be
   published without redistributing the raw records.
