# Operations and troubleshooting

## Daily research workflow

```bash
# one-time environment
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# synthetic demo (offline, no credentials)
topomarket demo
streamlit run app.py -- --profile demo

# private research against a local seed directory (owner data, outside the repo)
topomarket import --input-dir /path/to/seed/raw --output-dir /path/to/data
topomarket report --data-dir /path/to/data
topomarket status --data-dir /path/to/data
streamlit run app.py -- --profile private --data-dir /path/to/data
```

Imports write normalized tables, raw hash registry, parser reports and an immutable manifest.
Re-running the same import on identical bytes produces identical normalized tables.

## Windows operator UI

The repository also ships the ADP operator console for Windows (see the CodeFoundry project). On
TopoMarket specifically, the Streamlit UI runs with:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
streamlit run app.py -- --profile demo
```

## Common problems

| Symptom | Cause / fix |
| --- | --- |
| `No module named topomarket` | Activate the venv / install with `pip install -e .`, or run with `PYTHONPATH=src`. |
| `status` says "no data available" | The data directory is empty; run `topomarket import` (private) or `synthetic`/`demo` (synthetic). |
| `validate` exits `2` with "invalid manifest" | A manifest hash/count was modified; re-run the import/regenerate the demo instead of editing manifests. |
| Empty industry columns | Fixed in Step 2: section detection must read the French value-weighted block. Re-import the seed. |
| `pytest` skips private acceptance | `TOPOMARKET_SEED_DIR` is not set; this suite is opt-in and never runs in public CI. |
| UI shows synthetic badge incorrectly | Check the profile argument (`--profile demo` vs `private`); the demo profile is always synthetic. |
| Private data would be committed | Stop: `private_data/`, `.adp-inputs/` and local data directories must stay untracked; run `git status` and keep them out. |
| CI failed at `ruff format --check` | Run `ruff format .` and commit the formatted files. |
| Push to `main` rejected | `main` is protected: create a branch and a pull request (required checks must pass; squash merge). |
| Data refresh fails (after Step 3) | Keep the previous active snapshot readable; inspect the per-source report and retry only the failed source. |

## Diagnostic commands

```bash
topomarket --version
topomarket info --profile demo
topomarket status --data-dir ./data --json
topomarket report --data-dir ./data --json
pytest -q                                  # public suite
TOPOMARKET_SEED_DIR=/path pytest -q tests/private_acceptance
```

Logs and manifests live in the local data directory; CI logs and artifacts are on the
[Actions](https://github.com/SergeyGer/TopoMarket/actions) page.

## Next steps for operators

- Step 3 adds explicit refresh commands (`topomarket refresh --sources ...`), source status and
  recovery guidance; this page will be extended with the refresh runbook when that lands.
- Step 7 adds the full four-screen dashboard and its keyboard/accessibility behaviour.

