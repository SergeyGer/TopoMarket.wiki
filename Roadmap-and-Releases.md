# Roadmap and releases

TopoMarket is delivered in eight numbered steps, each with acceptance checks from the technical
specification. A step is complete when its acceptance checks are demonstrated in CI and/or a
documented private run, the change is merged through a protected `main`, and a release is tagged.

## Steps

| Step | Deliverables | Acceptance | Issue | Release |
| --- | --- | --- | --- | --- |
| 1 | Package/CLI/Streamlit shell, demo + private profiles, deterministic synthetic fixtures, snapshot manifests, CI/security/branch protection | A1 | closed | `v0.1.0` Step 1 - Runnable scaffold |
| 2 | Seed adapters (OpenIntro, FRED, Cboe, French, OFR), raw hash registry, parser reports, normalized tables, spec-aligned demo schema | A2 | #3 (closed) | `v0.2.0` Step 2 - Seed import |
| 3 | HTTPS refresh, conditional GET, staging/validation, atomic snapshot publication, revisions and last-good recovery | A3 | #4 (closed) | `v0.3.0` Step 3 - Update and recovery |
| 4 | Causal windows, delay embeddings, Rips H0/H1, anomaly score, warm-up, frozen configuration registry | A4 | #5 | next |
| 5 | Industry 60x12 cloud and Mapper graph with stable layout and inspection | A5 | #6 | planned |
| 6 | Labels, event matching, alert policy, comparator selection, bootstrap uncertainty, private ledger | A6 | #7 | planned |
| 7 | Four-screen interactive dashboard, global selection, keyboard/mobile/accessibility | A7 | #8 | planned |
| 8 | Release rehearsal: clean-checkout verification, public demo walkthrough, notices and lockfile | A8 | #9 | planned |

Supporting work: license and data-notice confirmation (#10), CI/security bootstrap (#2 closed),
dependency updates via Dependabot.

### Step 3 acceptance (A3) evidence

- Refresh runs over the four fixed HTTPS providers (FRED, Cboe, Kenneth French, OFR); conditional
  GET returns 304 and preserves the active snapshot.
- Atomic snapshot publication with single-writer lock; a failed required source keeps the last good
  snapshot readable and records the failure per source.
- Shorter FRED exports keep older price history; `tda_daily` stays at 9,250 rows; revisions are
  recorded for changed overlapping observations.
- Offline public tests cover 304/retries/revisions/broken archives/concurrency/recovery; opt-in
  private acceptance adds three A3 checks (8/8 total).
- Live refresh evidence: all four providers HTTP 200; second refresh all 304 without publication;
  `validate` passes on the active snapshot.

## Release process

1. Changes land on a branch and open a pull request against `main`.
2. Required checks must be green: `tests (py3.11)`, `tests (py3.12)`, `dependency audit`,
   `analyze (python)`.
3. The PR is squash-merged (linear history); the branch is deleted automatically.
4. A release is created with notes that summarize the delivered step and its acceptance evidence.
5. Milestones are closed as their steps complete.

No release dates or schedules are published in the repository, issues or releases - releases are
identified by step number and semantic version only.

## Acceptance evidence expectations

- A1: clean checkout starts the synthetic demo offline; profile/source labels are visible; no
  private data or secrets are tracked.
- A2: 19,343 price rows, 9,250 complete study rows, the 2018-11-29 source discrepancy and 96 blank
  FRED cells, 2020-03-16 golden values and byte-identical re-import.
- A3+: defined in the corresponding issue and demonstrated by tests/documented runs.

