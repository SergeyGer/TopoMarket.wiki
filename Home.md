# TopoMarket

TopoMarket is a personal open-source research application that shows how the shape of US equity
returns changes over time and tests whether those changes precede a sharp fall in the S&P 500.
For each available US market close the application computes a **topological anomaly score**; the
owner can trace a reading back to the returns that produced it, replay a historical episode one
session at a time, and compare warnings with simpler indicators.

The forecast target is fixed before evaluation: a fall of at least **10% from the selected close
within the next 20 index sessions**. A working dashboard and a positive forecasting result are
separate release decisions; the application can ship with an experimental score.

**Live demo (v1.3.1):**
<https://topomarket-juhbvrgk2k67pnr6qbpfmc.streamlit.app/> (Streamlit Community Cloud).
**One-minute film:** [player, captions and transcript](https://sergeyger.github.io/TopoMarket/watch/index.html);
download the [MP4](https://sergeyger.github.io/TopoMarket/watch/index.html) or
[SRT](https://github.com/SergeyGer/TopoMarket/releases/latest/download/TopoMarket_demo_60s.srt) separately.
The public app, README examples, screenshots, social preview and video use the synthetic
`showcase/` fixture only; genuine market data is never committed or published.

## Current status

**v1.3.1 is released** (tag `v1.3.1`; final evidence on `main`): the public app serves 1.3.1,
hosted signed-out checks are 10/10, and the one-minute film/captions are attached to the release.
All v1.3.1 acceptance-review fixes are released and verified: manual reverse-window wording,
one-click date synchronisation, computed Replay threshold text, interactive Mapper node selection and
reconciled release evidence (hosted 12/12). The next planned work is a separate
[TDA research cycle](https://github.com/SergeyGer/TopoMarket/issues/108). Delivery history and the full status table live in
[Roadmap and releases](Roadmap-and-Releases).

- [Watch the one-minute film](https://sergeyger.github.io/TopoMarket/watch/index.html)
- [Mathematics reference](Mathematics)
- [Acceptance evidence](https://github.com/SergeyGer/TopoMarket/blob/main/docs/ACCEPTANCE_v1.3.md)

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
  [one-minute video](https://sergeyger.github.io/TopoMarket/watch/index.html).
- [Release and packaging](Release-and-Packaging) - release checks, dependency lock, artifacts and the public walkthrough.
- [Refresh and recovery runbook](https://github.com/SergeyGer/TopoMarket/blob/main/docs/REFRESH.md).

## Data and licensing

The public demo uses project-generated **synthetic** data only (seed 42, manifest-marked). Private
market data, snapshots and exports are never committed. Code is MIT licensed; provider data terms
are described in [NOTICE](https://github.com/SergeyGer/TopoMarket/blob/main/NOTICE.md) and
[Security and data notices](Security-and-Data-Notices).

