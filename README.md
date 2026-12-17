# Is daytime heat rising? — six countries compared (static)

A self-contained static recreation of the Mission-2 Streamlit climate dashboard
(`climate-mission2-dashboard`), built for GitHub Pages. It compares daytime
maximum-temperature (TMAX) trends across six countries from GHCN-Daily station
records, with Israel as the reference country.

**➡️ Open [`docs/index.html`](docs/index.html)** in any browser — it is fully
self-contained (data embedded inline, zero external requests) and works offline.

## What's inside

Five tabs mirroring the Streamlit original:

- **🌍 World** — warming-rate and precipitation-trend bars with 95% CIs, plus a
  bubble map of warming rates.
- **📊 Compare** — annual TMAX-anomaly trajectories, recent-vs-long-run warming,
  and signal pervasiveness (% of stations FDR-significant).
- **🔎 Country detail** — per-country verdict tiles, trend lines with slope-CI
  fans, and a station-coverage map coloured by each station's own trend.
- **🇮🇱 Israel in context** — Israel ranked against the other five (greyed),
  and Israel's line against the min–max envelope of the rest.
- **ℹ️ Methods** — pipeline, statistics, comparability limits, and caveats.

Country and year-range filters apply to World / Compare / Israel (Israel is
always pinned) and round-trip through the URL query string, as in the original.

## Headline findings (since 1980)

- **Every country warms significantly.** Israel has the highest point estimate
  at **+0.54 °C/decade** (95% CI [0.47, 0.61]), ahead of Sweden (+0.50) and
  Spain (+0.40) — but the top confidence intervals overlap, so this is a lead
  within a close cluster, not a statistically separable #1.
- **No country shows a significant since-1980 precipitation trend**; all five
  rain networks read n.s. Thailand is temperature-only (0 rain stations).
- Israel and Sweden show 100% of stations warming-significant after BH-FDR;
  Canada is lowest at 62.5%.

## Data & method

Numbers are computed from the app-facing aggregates of the source project
(`countries.csv`, `national_annual.csv`, `trends.csv`, `stations.csv`; last
processed 2026-07-11), embedded inline as JSON. TMAX anomalies are against
1991–2020 normals, aggregated CRUTEM-style; trends are Theil–Sen slopes with
Hamed–Rao modified Mann–Kendall significance, moving-block-bootstrap 95% CIs,
and BH-FDR across countries. This is a **comparative case-study sample, not a
global estimate**, in detection framing only — see the Methods tab for the
binding caveats (including differing station selection for Israel).

## Publishing

Enable GitHub Pages once — **Settings → Pages → Source: Deploy from a branch →
`main` / `/docs` → Save** — and the dashboard goes live at the repo's
`*.github.io` address. Note the maps are schematic lon/lat plots (no basemap
tiles), keeping the page dependency-free.
