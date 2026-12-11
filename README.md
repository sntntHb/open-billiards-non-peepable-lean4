# Negative Resolution of Dettmann's Open Problem 19: One Cannot "Peep" the Shape of a Drum (`arXiv:1007.4166`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4792](https://img.shields.io/badge/unsolved--science-PR%20%234792-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4792)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990767.svg)](https://doi.org/10.5281/zenodo.24990767)
[![Verify Lean 4](https://github.com/sntntHb/open-billiards-non-peepable-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/open-billiards-non-peepable-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) negative resolution of **Open Problem 19** (*"Can you 'peep' the shape of a drum?"*) in Carl P. Dettmann, *Recent advances in open billiards with some open problems* (`arXiv:1007.4166`, `ARXM-30158`).

## Main Results

We prove that **one cannot "peep" the shape of a planar open billiard from its continuous-time survival probability $P(t)$** — even when $P(t)$ is known identically for all $t \ge 0$ under both the normalized interior equilibrium measure $\mu_{\Omega}$ and the normalized hole-injection measure $\mu_{H}$, and even when area, perimeter, hole length, relative hole size, and single-hole connectedness are all fixed:

1. **Isometric Reflection-Folding Survival Invariance & Transfer:** Any two open billiards sharing a common reflection quotient $(Q, H_Q)$ have identically equal $P^{\text{flow}}(t)$ and $P^{\text{inj}}(t)$ for all $t \ge 0$.
2. **Equal-Area, Equal-Perimeter, Equal-Hole-Length, Single-Hole Non-Congruent Pair ($\mathcal{D}_1$ vs. $\mathcal{D}_2$):** Unfolding the Pythagorean convex quadrilateral $Q = \text{conv}\{(0,0), (2,0), (7/5, 4/5), (0,1)\}$ across its two unit-length edges yields a strictly convex pentagon $\mathcal{D}_1$ and a strictly non-convex hexagon $\mathcal{D}_2$ with identical area ($3$), perimeter ($6 + 2\sqrt{2}$), hole length ($4$, single connected hole), and identical $P^{\text{flow}}(t)$ and $P^{\text{inj}}(t)$ for all $t \ge 0$, yet provably non-congruent ($7121/625 < 16$).
3. **Convex Pair ($R$ vs. $T$) & Infinite Convex Family ($R_k$):** The convex $1/2 \times 1$ rectangle $R$ and convex right isosceles triangle $T$ (and the infinite family $R_k = [0, k] \times [0, 1]$) are pairwise non-congruent convex open billiards sharing identical $P(t)$ for all $t \ge 0$.

*Scope note:* Completely disjoint from open PR `#3074` (recovering an open rectangle's reflector lengths from its survival tail).

## Files

- [`OpenBilliardsNonPeepable.lean`](OpenBilliardsNonPeepable.lean) — 784-line standalone pure Lean 4 (`Init`-only) formalization (14 exported theorems audited to standard axioms only).
- [`verify_all.py`](verify_all.py) — portable stdlib-only exact rational geometry, specular ray-tracing, and Lean hygiene verifier.
- [`REPORT.md`](REPORT.md) — complete mathematical proof and verification summary.

## Verification

```bash
lean OpenBilliardsNonPeepable.lean
python verify_all.py
```

Requires Lean 4 `v4.36.0` and Python 3.10+.
