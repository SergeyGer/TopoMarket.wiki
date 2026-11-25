# Security and data notices

## Reporting

Do not open public issues with exploitable vulnerability details; contact the repository owner
directly. Planned hardening work is tracked with the `type: security` label. See
[SECURITY.md](https://github.com/SergeyGer/TopoMarket/blob/main/SECURITY.md).

## What the repository never contains

- private market data, local snapshots, derived exports or research ledgers;
- credentials, provider API keys, `.env` files, tokens or certificates;
- local caches or data directories.

`.gitignore` excludes these paths; CI scans tracked files and secret scanning with push protection
is enabled.

## Supply chain controls

- Dependabot alerts and automated security fixes.
- `pip-audit` for installed dependencies, `bandit` for Python source, `detect-secrets` over
  tracked files, CodeQL static analysis.
- Branch protection on `main` with required checks and admin enforcement - every change is a
  reviewed, CI-verified pull request.

## Public hash allowlist

The tracked secret scan allowlists the frozen topology registry JSON and the synthetic
`showcase/` JSON files. They contain public SHA-256 configuration/content hashes (deterministic
identities verified by tests and `release-check`), not credentials or private material. The
allowlist is documented in `.github/workflows/security.yml`.

## Synthetic vs genuine data

The public demo uses project-generated synthetic data only. Synthetic rows, manifests, identifiers
and UI labels are marked as synthetic; they must never be presented as market history. Private
research data is supplied by the owner and is not redistributed by this repository.

## Provider notices

| Source | Provider | Notes |
| --- | --- | --- |
| Daily S&P 500 history | OpenIntro / Yahoo Finance | Historical daily index observations |
| S&P 500 price index | S&P Dow Jones Indices via FRED | Reproduction/distribution may require prior permission |
| Spot VIX history | Cboe Global Markets | Official daily spot-index archive |
| 12 US industry portfolios | Kenneth R. French Data Library | Daily value- and equal-weighted returns; retrospective releases |
| Financial Stress Index | Office of Financial Research | Reporting lag and revisions |

Before publishing genuine data, screenshots or downloadable derivatives, review the provider's
current terms. The code license does not relicense market data. Full attribution is in
[NOTICE.md](https://github.com/SergeyGer/TopoMarket/blob/main/NOTICE.md).

## Code license

MIT (see [LICENSE](https://github.com/SergeyGer/TopoMarket/blob/main/LICENSE)); the license and
data-notice review before the public release is tracked in issue #10.

## v1.0 publication rule

The public app, README examples, screenshots (`docs/assets/screenshots/`), the GitHub social
preview (`docs/assets/social_preview.png`), the 16:9 opening/end cards and the one-minute demo video
are all produced from the committed synthetic `showcase/` fixture (snapshot `showcase-synthetic`,
seed 4242) only. The hosted app is read-only with respect to provider data: no uploads, provider
credentials, private seed, external data calls or server-side persistence. Genuine market data,
provider downloads, derived tables and charts remain outside Git, release assets and published
media; provider terms in `NOTICE.md` still apply. The code is MIT; the dependency license audit
confirms no strong-copyleft dependency.
