# Dashboard (v1.0)

The Streamlit shell has four screens over one authoritative selected session. It opens directly on
**Structure** with the bundled synthetic showcase and no flags.

## Run

```bash
python -m pip install -e ".[ui]"
streamlit run app.py                      # public synthetic showcase (5,673 sessions)
streamlit run app.py -- --profile private --data-dir /path/to/data
```

Hosted release: <https://topomarket-juhbvrgk2k67pnr6qbpfmc.streamlit.app/> (Streamlit Community
Cloud, root `app.py`, pinned `requirements.txt`, Python 3.12). Without Streamlit,
`python app.py -- --profile demo` prints a plain-text four-screen summary.

## Screens

- **Structure (v1.1 Market Structure Studio)** - interactive Plotly frame: fixed-position 12-industry correlation network with direct box-selection inspector and a clickable compact timeline, three above-fold metrics, guided Quiet -> Stress -> Explain -> Replay tour, two-window comparison with honest regime-contrast wording, Mapper view and inline Takens/H1 explanation. 12-industry Pearson correlation network (fixed positions, trailing 60 valid
  returns, fixed `r >= 0.80` cutoff, `n/66` pair accounting, node inspector), Mapper view placed by
  volatility lens band (node area = membership, edge width = shared portfolios, member/edge
  inspectors, keyboard-operable edge picker), shared S&P 500 / VIX / score timeline with frozen
  threshold and symbol+text alert markers, and the score explanation (56-point Takens window dim 3 /
  lag 2, 2-D display-coordinate scatter, H1 birth-death diagram with the longest finite lifetime
  highlighted, industry PCA scatter). Four deterministic presets: quiet, stress transition,
  late-warning teaching example (labelled, excluded from evaluation) and missed warning.
- **Replay** - blind by default: the selected date is applied before any payload is built, history
  and features are sliced at the cutoff, and no post-cutoff values are serialized. **Reveal next 20
  sessions** adds only the outcome layer (origin close, 10% boundary, lowest close, first breach,
  maximum decline, pending state); **Hide outcome** removes it; changing the session resets reveal.
- **Validation** - frozen evaluation runs (`reports/evaluation*.json`) with the corrected credit rule,
  complete-series average precision, common eligible dates, false-alert rate, sample size, bootstrap
  uncertainty, limitations/evidence wording, drill-down and CSV export.
- **Data** - independent S&P 500 price / VIX / industry-return calendars with ranges, gaps and the
  stale-map marker, source coverage, last successful refresh, revisions, errors and the private-only
  validated refresh action. The public demo is read-only.

## Global selection and keyboard

Screen, mode (latest/replay), session date, reveal, network view, selected edge, industry member and
evaluation run persist across screens. The session-date widget is scoped to the selected date so a
preset/alert-jump/previous-next change is never reverted by stale widget state. Keyboard: previous/
next session, reveal, blind, next member (Alt+Arrow, Alt+R, Alt+B, Alt+M). The selection/window API
is Streamlit-free and unit-tested.

## Accessibility and visual rules

Neutral canvas, teal market series, amber threshold/alerts, alerts distinguished by symbol + text,
labelled inputs, table/text alternatives for every chart, visible keyboard focus, reduced-motion
support, fixed graph positions across date changes, and responsive stacking at 390 px with the node
inspector below the map. Text tokens are asserted at WCAG AA contrast (>= 4.5:1).

## Performance and evidence

Cached date-change p95 target <= 500 ms; measured **0.06 ms** on the release checkout
(`topomarket.ui.performance` records values, environment and build metadata). The landing graph was
measured fully above the fold at 1440x900 (y=342..895; see
`docs/assets/screenshots/capture_measurements.json` in the repository). Browser-level evidence and
the acceptance matrix are in `docs/ACCEPTANCE_v0.9.md`; version 1.0 evidence is recorded with the
final release.

## Tests

Public: selection/accessibility contracts, screen payload builders, replay-safety mutation tests,
chart builders, injected fake-Streamlit rendering, real Streamlit `AppTest` flows (default boot,
presets, mapper edge picker, replay reveal, date persistence) and performance thresholds. Opt-in
private acceptance covers the real 9,250-row snapshot.


## Watch and read

- [Watch the 60-second demo](https://sergeyger.github.io/TopoMarket/watch/index.html) (browser player with captions and transcript).
- [Mathematics reference](https://github.com/SergeyGer/TopoMarket/blob/main/docs/MATHEMATICS.md).
- [Acceptance evidence v1.1](https://github.com/SergeyGer/TopoMarket/blob/main/docs/ACCEPTANCE_v1.1.md); v1.2 evidence lands with the release.

Owner-approved film: [YouTube](https://youtu.be/8Xyp-BDM88Q).
