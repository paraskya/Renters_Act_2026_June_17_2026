# Replication: Identification, Incidence and the Renters' Rights Act 2025

McCrorie & Paraskevopoulos (2026), submitted to *The Economic Journal*.

## Contents
- `replicate.py` — freezer and offline replication script.
- `data/` — four frozen analysis inputs (created by the freeze step).
- `output/` — LaTeX tables (created by the replication run).

## How to reproduce

This repository ships the four frozen CSVs in `data/`. Reproducing every
table (step 3) therefore requires nothing beyond this repository and the
pinned dependencies; the raw ONS, HMCTS and Census sources are NOT needed.

1. Install dependencies (pinned for byte-stability):
   `pip install -r requirements.txt`
2. (Maintainer only, optional) Rebuild the frozen inputs from the original
   raw sources. This is the step that constructed `data/` and is not needed
   to reproduce the tables. The raw path must be set to wherever the source
   files sit, whether a local folder or a mounted Drive; the script defaults
   to the Google Drive location used to build the archive, so on any other
   machine pass `--raw` explicitly:
   `python replicate.py --freeze --raw /path/to/Renters_Act/data`
   A local folder works identically: `python replicate.py --freeze --raw ./raw_data`.
   In Colab, mount Drive (done automatically) and point `--raw` at the
   mounted path.
3. (Anyone) Reproduce all tables offline:
   `python replicate.py`
   This reads only the four CSVs in `data/`, makes no network calls, and
   needs no raw path.

Nine tables are written to `output/` and map to the manuscript as
table1=Table 1, table2=Table 2, table3=Table 3, table4=Table 4,
table5=Table 5, table6=Table 6, and in the appendix tableA_supply_controls=
Table A.1, tableA_demand_robust=Table A.2, tableA_windows=Table A.3. A
combined `tables.tex` concatenates all nine.

## Frozen inputs (`data/`)
- `xsection.csv` — 288 English local authorities; the cross-sectional
  analysis file (PRS stock, rents, instruments, controls, demand shifters,
  student-town flag).
- `long_difference.csv` — 281 authorities; 2011 and 2021 PRS stock, rent
  changes, the Section 21 instrument and controls.
- `ld_windows.csv` — a separately constructed robustness panel holding three
  alternative rent-change windows for Table A.3, rebuilt directly from PIPR.
  Its purpose is to confirm sign stability and first-stage strength across
  endpoints; its own 2015 to 2021 column is constructed differently from the
  `delta_ln_rent` used in Table 4 and need not match that headline magnitude.
- `panel.csv` — balanced 292-authority panel, 2015 to 2024, of rent and
  house-price growth, used to compute the cross-sector pass-through phi.

All four files are derived local-authority aggregates constructed from the
primary sources listed below and are redistributed here under the Open
Government Licence v3.0. They contain no individual-level or address-level
data.

## Data provenance and one limitation

PRIMARY SOURCES (used at the freeze step only): ONS Census 2021 topic
summaries via NOMIS (TS054, TS044, TS052, TS012); ONS Price Index of
Private Rents; HM Courts and Tribunals Service Mortgage and Landlord
Possession Statistics; ONS affordability statistics and ASHE; UK House
Price Index.

LIMITATION (2011 Census stock). The 2011 PRS stock in
`long_difference.csv` was constructed on a 2021-boundary-harmonised version
of Census 2011 table KS402EW. It does not reconcile against the raw
2011-boundary bulk file because of boundary reorganisation (for example
E06000054, E06000017, E07000088/89/92). It is therefore deposited as a
frozen derived input rather than rebuilt from the raw bulk file.
