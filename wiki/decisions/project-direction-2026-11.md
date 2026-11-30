status: open
sources: [[decisions/open-archive-from-backup]], [[decisions/weathernext-anticipation-not-datasource]], [[decisions/weathernext-surge-watch-design]], [[projects/warning-chain-observatory]], Fala.BR protocol 21210.012897/2026-66 (MAPA reply of 2026-11-27)
updated: 2026-11-30

# Project direction after the archive: portfolio, observatory, impact

## Context

By 2026-11-30 every route toward the original product had closed or was
waiting on someone else:

- **Public alerts:** rejected (official channel exists; legal and trust
  risk) — [[decisions/open-archive-from-backup]].
- **Cross-source correlation:** Camada 5 never merged two sources
  (0 of 4,251 observations) and is frozen.
- **Open archive:** built and running daily, but publication waits for the
  data licences. The LAI request to MAPA/INMET (protocol
  21210.012897/2026-66) was reclassified by MAPA from *Acesso à
  Informação* to an ombudsman *Solicitação* and closed on 2026-11-27 with a
  pointer to SEI's *Solicitar Consulta Técnica*, answering none of the
  four questions.
- **WeatherNext live:** retired 2026-11-16; running it live adds nothing
  for analysis, because the historic table keeps every forecast run. The
  live-only uses (public indicator, B2G) hit the terms' §3/§4(b)/§6.

## Decision (maintainer, 2026-11-30)

1. **Portfolio.** The project stays as it is and keeps running. The
   collector on the VM accumulates history at near-zero cost.
2. **Academic result, later.** The analytical output is the
   [[projects/warning-chain-observatory]]: impact-based verification of the
   forecast → warning → alert chain over the 2026–2027 rainy season.
3. **Impact for CEMADEN and INMET.** The observatory's findings go to those
   teams directly. They are the users, not the general public.

## Consequences

- No new product layer. Camadas 6–8 stay `blocked` and are not the
  direction; their pages are unchanged.
- The WeatherNext timers stay off; the observatory uses the historic table
  after the season.
- The archive's publication is no longer the goal that unblocks the
  project. Statistics and findings can be published without redistributing
  raw records.
- **Licence requests, scoped down.** A new *Acesso à Informação* request
  to MAPA/INMET with only the licence, API-documentation and history
  questions (citing the reclassified protocol) is worth filing if the
  archive is to be published. The technical consultation via SEI is not
  needed: the time zone and cancellation questions were answered by our
  own measurements ([[raw/analise-inmet-2026-11-23]],
  [[raw/analise-inmet-cancelamentos-2026-11-24]]).
- **What must happen before the season's data is used:** the observatory's
  prerequisites P1–P5, cancelled INMET warnings (#153) first.
