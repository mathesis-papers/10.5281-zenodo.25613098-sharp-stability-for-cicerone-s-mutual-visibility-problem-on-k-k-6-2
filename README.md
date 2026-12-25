# Sharp stability for Cicerone's mutual-visibility problem on K(k+6,2)

**Authors:** Haobo Ma, Wenlin Zhang

For the mutual part of Cicerone's Problem 1 (arXiv:2612.20000v1, §6.3, p. 26), we show that Cicerone's construction of all pairs avoiding one point gives every maximum k-fault-tolerant mutual-visibility set in K(k+6,2) for integers k ≥ 1. The maximum is M = binom(k+5,2). If the selected pairs must cover every point, the maximum drops to M−3 for k ≥ 2 and to M−2 for k = 1. We prove the sharp drop by bounding the degrees in the graph of omitted pairs.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25613099](https://doi.org/10.5281/zenodo.25613099)
- Concept DOI: [https://doi.org/10.5281/zenodo.25613098](https://doi.org/10.5281/zenodo.25613098)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [cicerone-2026-kneser-plus-six-mutual](https://mathesis-omega-research.apps.chrono-ai.fun/papers/cicerone-2026-kneser-plus-six-mutual?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Sharp stability for Cicerone's mutual-visibility problem on K(k+6,2). Mathesis, version 1. https://doi.org/10.5281/zenodo.25613099

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/1fbee3f796a77b77bed2de6f4d21dca8386761c8/D5/S3/Combinatorics/Graph/Kneser/FaultVisibilitySix.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
