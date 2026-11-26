# Mathematics

TopoMarket's versioned mathematical reference is published in the repository:
[`docs/MATHEMATICS.md`](https://github.com/SergeyGer/TopoMarket/blob/main/docs/MATHEMATICS.md).

It defines, with units and executable worked examples (current reference revision matches the v1.3.0 report; historical v1.1 identity values are retained where relevant):

- the price signal: 60 finite S&P 500 log returns, robust median/MAD scaling (1.4826 x MAD), delay
  coordinates, N = 56 points, Vietoris-Rips persistence over GF(2), H0/H1 finite lifetimes and the
  longest retained H1 lifetime L;
- the percentile score: D_t = |L_t - median(previous 252 valid L)| and
  S_t = 100 x (below + 0.5 x tied) / 252, with the 189-below/6-tied example giving 76.19;
- the correlation network (60 daily simple returns, paired Pearson, inclusive 0.80 cutoff,
  **full-precision qualification** with six-decimal display tags), the 12-industry point cloud and the
  Mapper graph;
- the decision and uncertainty rules: 10% target within 20 index sessions, pending/chain breach
  handling, one credit per episode, development/fit/holdout periods and purge, percentile selection,
  tied-score average precision and the with-replacement moving-block bootstrap (v2);
- interpretation caveats: Takens-inspired representation only, no crash probability, and the
  experimental status of the early-warning claim.

Implementation and public tests are linked from each section of the reference. Private historical
aggregates are kept outside the repository.
