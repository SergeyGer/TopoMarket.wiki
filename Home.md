# TopoMarket

TopoMarket is a personal open-source research application that shows how the shape of US equity
returns changes over time and tests whether those changes precede a sharp fall in the S&P 500.
For each available US market close the application computes a **topological anomaly score**; the
owner can trace a reading back to the returns that produced it, replay a historical episode one
session at a time, and compare warnings with simpler indicators.

The forecast target is fixed before evaluation: a fall of at least **10% from the selected close
within the next 20 index sessions**. A working dashboard and a positive forecasting result are
separate release decisions; the application can ship with an experimental score.

**Live demo (v1.1.0 deployed; v1.2 audit fixes merged, release pending):**
<https://topomarket-juhbvrgk2k67pnr6qbpfmc.streamlit.app/> (Streamlit Community Cloud).
**One-minute demo video:** [watch the synthetic-data walkthrough](https://github.com/SergeyGer/TopoMarket/releases/latest/download/TopoMarket_demo_60s.mp4)
([captions](https://github.com/SergeyGer/TopoMarket/releases/latest/download/TopoMarket_demo_60s.srt)).
The public app, README examples, screenshots, social preview and video use the synthetic
`showcase/` fixture only; genuine market data is never committed or published.

## Status

| Step | Scope | Acceptance | State |
| --- | --- | --- | --- |
| 1 | Runnable scaffold: package, CLI, Streamlit shell, demo/private profiles, synthetic fixtures | A1 | Delivered - release `v0.1.0` |
| 2 | Local seed import: adapters, hash registry, parser reports, normalized tables | A2 | Delivered - release `v0.2.0` |
| 3 | Refresh and recovery: HTTPS sources, validation, atomic snapshots, revisions | A3 | Delivered - release `v0.3.0` |
| 4 | Persistent homology: windows, H0/H1, midrank anomaly score | A4 | Delivered - release `v0.4.0` |
| 5 | Industry explorer: 60x12 cloud and Mapper graph | A5 | Delivered - release `v0.5.0` |
| 6 | Chronological evaluation: labels, alerts, uncertainty, private ledger | A6 | Delivered - release `v0.6.0` |
| 7 | Interactive dashboard: four screens, selection, accessibility | A7 | Delivered - release `v0.7.0` |
| 8 | Package and rehearse the public release: release checks, lock, artifacts, walkthrough | A8 | Delivered - release `v0.8.0` |
| 9 | Upgrade: authoritative replay date, independent calendars, corrected evaluation, Structure/Replay experience | UI01-UI04, RE01, DA01, EV01 | Delivered - release `v0.9.0` |
| 10 | Upgrade: Community Cloud packaging, frozen presets, captioned demo video, hosted verification | CL01-CL03, VD01-VD02, A01-A07 | **Delivered** - release `v1.0.0` with hosted signed-out verification, demo video and presets |
| 12 | Release audit follow-up: R1-R3 evaluation integrity, U1-U5 visual trust, mathematics reference, README/watch page, new hosted film | audit | **In progress** - R1/R2/R3, U1-U3/U5, U4, math and README/watch page merged; U2-U5/E2E/browser evidence, film and v1.2.0 release pending |
| 11 | Acceptance-review follow-up: corrected calibration/evidence, causal blind Replay, Market Structure Studio, new film | F01-F03, WP-A..WP-D | **Delivered** - release `v1.1.0` with v1.1 evidence pack, interactive studio, causal Replay and new film |

Steps 1-8, the v1.0 upgrade and the v1.1 acceptance-review follow-up are delivered with green checks,
protected-branch merges and release tags `v0.1.0` ... `v1.1.0`. The final release includes the hosted signed-out verification, the
owner-approved one-minute demo video, frozen presets and the acceptance-evidence matrix in
`docs/ACCEPTANCE_v1.0.md`; the deferred calibration-recall review is tracked as #37.

## Quickstart

```bash
git clone https://github.com/SergeyGer/TopoMarket.git
cd TopoMarket
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -e ".[dev,ui]"

pytest -q
ruff check .
python -m compileall -q src tests app.py

topomarket demo                       # synthetic, offline, no credentials
streamlit run app.py                  # public synthetic showcase, no flags

# refresh fixed provider sources and publish an atomic snapshot (private profile)
topomarket import --input-dir /path/to/seed/raw --output-dir /path/to/data
topomarket refresh --data-dir /path/to/data
topomarket sources --data-dir /path/to/data

# compute the causal topological anomaly score (frozen default config)
topomarket topology --data-dir /path/to/data --out scores.csv

# industry explorer payload (cloud + Mapper graph) for a window end date
topomarket industries --data-dir /path/to/data --date 2020-03-16 --out industry.json

# chronological evaluation + evidence wording (+ optional private ledger)
topomarket evaluate --data-dir /path/to/data --report-out evaluation.json

# local private research profile (user-supplied data outside the repository)
streamlit run app.py -- --profile private --data-dir /path/to/data

# one-minute demos and production assets
# see docs/video/ in the repository: storyboard.json, narration.md, SRT, production_notes.md
python tools/video/build_demo_video.py
```

## Key links

- [Roadmap and releases](Roadmap-and-Releases) - what each step delivers and how releases are cut.
- [Architecture](Architecture) - package layout, data flow and component responsibilities.
- [Data contracts](Data-Contracts) - seed files, parsing rules and normalized table schemas.
- [Methodology](Methodology) - topology, labels, alert policy and evidence rules.
- [CLI reference](CLI-Reference) and [Profiles and local data](Profiles-and-Local-Data).
- [Development and CI](Development-and-CI) - branch protection, checks and contribution workflow.
- [Security and data notices](Security-and-Data-Notices) - what the repository never contains and
  provider terms.
- [Operations and troubleshooting](Operations-and-Troubleshooting).
- [Dashboard](Dashboard) - Structure/Replay/Validation/Data screens, replay safety, accessibility
  and performance.
- [Release and packaging](Release-and-Packaging) - dependency definitions, Cloud deployment and
  demo-video assets.
- [Live demo](https://topomarket-juhbvrgk2k67pnr6qbpfmc.streamlit.app/) and
  [one-minute video](https://github.com/SergeyGer/TopoMarket/releases/latest/download/TopoMarket_demo_60s.mp4).
- [Release and packaging](Release-and-Packaging) - release checks, dependency lock, artifacts and the public walkthrough.
- [Refresh and recovery runbook](https://github.com/SergeyGer/TopoMarket/blob/main/docs/REFRESH.md).

## Data and licensing

The public demo uses project-generated **synthetic** data only (seed 42, manifest-marked). Private
market data, snapshots and exports are never committed. Code is MIT licensed; provider data terms
are described in [NOTICE](https://github.com/SergeyGer/TopoMarket/blob/main/NOTICE.md) and
[Security and data notices](Security-and-Data-Notices).

