# Every direction graph is a CI-graph with respect to T ⋊ Z

[![Palomar Mechanical Preflight](https://github.com/linh-math-proofs/muzychuk-ponomarenko-yip-2612-04430-sec1/actions/workflows/palomar-preflight.yml/badge.svg)](https://github.com/linh-math-proofs/muzychuk-ponomarenko-yip-2612-04430-sec1/actions/workflows/palomar-preflight.yml)

**Author:** Linh V. H. Le (ORCID: [0009-0009-4743-5806](https://orcid.org/0009-0009-4743-5806))  
**Zenodo Archive (Concept DOI):** [https://doi.org/10.5281/zenodo.24963031](https://doi.org/10.5281/zenodo.24963031)  
**Source Problem:** [arXiv:2612.04430](https://arxiv.org/abs/2612.04430)  
**Read:** [Overview](proof-overview.pdf) · [Research Note](NOTE.pdf) · [Review Guide](REVIEW_GUIDE.md)

## Quick Idea (Overview)

[![Research Overview](OVERVIEW.png)](proof-overview.pdf)

**Download:** [Overview PDF](https://github.com/linh-math-proofs/muzychuk-ponomarenko-yip-2612-04430-sec1/raw/main/proof-overview.pdf) · [Research Note PDF](https://github.com/linh-math-proofs/muzychuk-ponomarenko-yip-2612-04430-sec1/raw/main/NOTE.pdf) · [Preview PDFs on Zenodo](https://doi.org/10.5281/zenodo.24963031)

Muzychuk, Ponomarenko, and Yip (arXiv:2612.04430) established that when q → ∞ through prime powers, almost all direction graphs X(F_q, D) on the vector space F_q^2 are CI-graphs over the group G = T ⋊ Z of translations and nonzero scalar multiplications, and asked in Section 1 whether every direction graph is a CI-graph. We prove—and formally verify in Lean 4—that this holds for every finite field F_q and every subset D ⊆ PG(1, F_q). As an informal corollary given in the accompanying research note (not formalized in Lean), this yields a deterministic polynomial-time isomorphism test for Problem A whose exponent does not depend on the field degree.

- **Axioms.** Every verified theorem depends only on Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`). There is no `sorry`, no `native_decide`, and no custom axiom in any proof module (`Defs.lean`, `Solution.lean`, and helper modules); `Challenge.lean` holds `sorry` stubs by design as the challenge specification.
- **Versions.** Lean `v4.35.0` (`leanprover/lean4:v4.35.0`) and Mathlib `56a005855ea17e0b0958f73ec801ae140b0a1679`.
- **Size.** 14 Lean modules (10,386 lines total), including the 146-line standalone specification [`Challenge.lean`](Challenge.lean).

## What is proved

The formal statement is fixed in [`Challenge.lean`](Challenge.lean) (146 lines, SHA-256 `82751a7e2ac3cd0b…`), which imports only Mathlib and contains the definitions, sanity anchors, and target theorem statement(s). What a human reviewer must check is only `Challenge.lean` and the Mathlib definitions it uses; Lean's kernel checks everything else.

| declaration | role | module |
|---|---|---|
| `MPY2612Sec1.answer` | exported answer / definition | [`Challenge.lean`](Challenge.lean) / [`Solution.lean`](Solution.lean) |
| `MPY2612Sec1.main_target` | main verified theorem | [`Challenge.lean`](Challenge.lean) / [`Solution.lean`](Solution.lean) |

**Dictionary to the paper:**

| Lean | Paper |
|---|---|
| `MPY2612Sec1.PG1` | Projective line PG(1, F) over a field F, realized as Projectivization F (F × F) |
| `MPY2612Sec1.directionGraph` | Direction graph X(F, D) on F^2 with distinct vertices u, v adjacent iff [u - v] ∈ D |
| `MPY2612Sec1.affHomothety` | Affine homothety x ↦ c·x + b on F^2 (c ∈ F^×, b ∈ F^2) |
| `MPY2612Sec1.translationScalarGroup` | Translation-scalar subgroup G = T ⋊ Z ≤ AGL(2, F) |
| `MPY2612Sec1.IsGInvariant` | G-invariance of a simple graph X on Ω |
| `MPY2612Sec1.IsCIGraph` | CI-graph property of X with respect to G (Definition 1.2 of arXiv:2612.04430) |
| `MPY2612Sec1.EveryDirectionGraphIsCI` | Theorem 1.1: every direction graph X(F, D) over a finite field F is a CI-graph with respect to T ⋊ Z |
| `MPY2612Sec1.exists_addEquiv_connSet_of_iso` | Prime-subfield affineness reduction (Theorem 4.1 of arXiv:2612.04430, proved in ModAffineness.lean via the BBBSSz/Ball direction theorem) |
| `MPY2612Sec1.sylow_rigidity_semilinear` | Norm-fiber untwisting and Sylow-r rigidity (Lemmas 3.1 and 3.3, ModSylowRigidity.lean) |
| `MPY2612Sec1.quadratic_semilinear` | Quadratic case q = s^2 via regulus incidence counting (Lemma 4.2, ModQuadratic.lean) |
| `MPY2612Sec1.case64_semilinear` | Remaining Zsigmondy exception q = 64 (Lemma 4.3, ModCase64.lean) |
| `MPY2612Sec1.main_target` | Affirmative resolution of the Section 1 open question (answer = true, EveryDirectionGraphIsCI) |

**Scope:** Proves MPY2612Sec1.EveryDirectionGraphIsCI (with answer := true): for every finite field F and every subset D ⊆ PG(1, F), the direction graph X(F, D) is a CI-graph with respect to G = T ⋊ Z. Checked with lake build, leanchecker, and Comparator (–paranoid) using only standard Lean axioms (propext, Classical.choice, Quot.sound). The deterministic polynomial-time isomorphism-testing algorithm for Problem A and its O~(q^4) runtime bound (Corollary 1.2) are informal results given only in the accompanying research note (NOTE.pdf) and are not formalized in Lean.

**Mechanization boundary:** Theorem 1.1 (EveryDirectionGraphIsCI) and all mathematical dependencies used in its proof — including prime-subfield affineness (Theorem 4.1 of arXiv:2612.04430), the BBBSSz/Ball finite-field direction theorem, Zsigmondy's theorem, Babai's criterion, norm-fiber untwisting, Sylow-r rigidity, the quadratic regulus case q = s^2, and the q = 64 exception — are fully mechanized in Lean using only standard axioms (propext, Classical.choice, Quot.sound). The algorithmic runtime bound in Corollary 1.2 (deterministic O (q^4) enumeration over PΓL(2, F_q)) is prose-only in NOTE.pdf.

See [`REVIEW_GUIDE.md`](REVIEW_GUIDE.md) for the verbatim specification, module map, and full trust-base audit.

## Verification status

| check | result |
|---|---|
| Lean kernel & Comparator | PASS — verified with `lake build`, `leanchecker`, and `lake comparator --paranoid` (`0` `sorry` in proof modules; axioms: `propext`, `Quot.sound`, `Classical.choice`). |
| Static anti-cheating scan | PASS (`files=14 violations=0`) — comment-stripped scan for `sorry`, `admit`, `axiom`, `native_decide`, `implemented_by`, `extern`, `unsafe`, `opaque`, `partial def`, and metaprogramming (`Challenge.lean` target stubs exempt from `sorry` only). |
| Frozen specification digests | `Challenge.lean` `82751a7e2ac3cd0b…`, `Defs.lean` `329039f005e96ba0…` (full SHA-256 in [`REVIEW_GUIDE.md`](REVIEW_GUIDE.md)). |
| GitHub Actions preflight | [`.github/workflows/palomar-preflight.yml`](.github/workflows/palomar-preflight.yml) runs Palomar Mechanical Preflight on `main`. |
| Companion computational sanity check | PASS — [`scripts/verify_alt.py`](scripts/verify_alt.py) (finite/numerical checks accompanying the paper proof, not a formal proof; requires `pip install galois numpy pynauty`). |

## How to verify

**Prerequisites:**
- **Lean / elan:** Install [elan](https://github.com/leanprover/elan) (automatically selects `leanprover/lean4:v4.35.0` from `lean-toolchain`). Allow ~7 GB of disk space for the prebuilt Mathlib `.olean` cache.
- **Comparator (optional full replay):** On Linux, `lake comparator --paranoid` uses `bubblewrap` (`bwrap`, e.g. `sudo apt install bubblewrap`).
- **Python 3.10+:** Install required packages: `pip install galois numpy pynauty`.

```bash
git clone https://github.com/linh-math-proofs/muzychuk-ponomarenko-yip-2612-04430-sec1
cd muzychuk-ponomarenko-yip-2612-04430-sec1
lake exe cache get   # fetch prebuilt Mathlib .olean files
lake build
lake env lean --stdin <<< $'import Solution\n#print axioms MPY2612Sec1.main_target'
lake comparator --paranoid   # independent kernel & spec-equivalence check (Linux + bwrap)
python3 -m pip install galois numpy pynauty
python3 scripts/verify_alt.py
```

## Repository layout

| path | what |
|---|---|
| [`proof-overview.pdf`](proof-overview.pdf) | Short standalone Overview of the result, obstruction, and proof mechanism |
| [`NOTE.pdf`](NOTE.pdf) / [`NOTE.tex`](NOTE.tex) | Complete self-contained Research Note (PDF and LaTeX source) |
| [`Challenge.lean`](Challenge.lean) | **Trusted specification** (standalone problem definitions, sanity anchors, and target theorem) |
| [`Defs.lean`](Defs.lean) | Shared definitions imported by proof modules (matching the definitions in `Challenge.lean`) |
| [`Solution.lean`](Solution.lean) | Top-level Lean 4 proof assembly |
| [`ModAffineness.lean`](ModAffineness.lean), [`ModBasics.lean`](ModBasics.lean), [`ModCase64.lean`](ModCase64.lean), [`ModDirDefs.lean`](ModDirDefs.lean), [`ModDirLinearized.lean`](ModDirLinearized.lean), [`ModDirRedei.lean`](ModDirRedei.lean), +5 more | Supporting Lean 4 proof modules |
| [`comparator.json`](comparator.json) | Comparator target declarations and permitted axiom list |
| [`formalization.yaml`](formalization.yaml) | Machine-readable formalization metadata (Palomar / Mathlib initiative schema v0.4) |
| `lean-toolchain`, `lakefile.toml`, `lake-manifest.json` | Pinned Lean toolchain and Mathlib dependency versions |
| [`REVIEW_GUIDE.md`](REVIEW_GUIDE.md) | Human review guide: verbatim specification, module map, anti-cheating scan, and trust base |
| [`scripts/verify_alt.py`](scripts/verify_alt.py) | Independent standalone verification script(s) |
| [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE) | Citation metadata and Apache-2.0 license |

## Trust base

You trust:
- the Lean `v4.35.0` kernel;
- Mathlib (`56a005855ea1`) and its pinned dependencies in `lake-manifest.json`;
- [`Challenge.lean`](Challenge.lean) (or the top-level theorem statements) and the Mathlib definitions it uses.

All proof modules are compiled from source and checked by Lean's kernel.

## Notes

- **AI assistance.** The proof search, computational verification, Lean formalization, and exposition were developed with extensive assistance from AI language models. AI systems are not authors; the author takes full responsibility for the released work.

## License

This repository is licensed under the Apache License, Version 2.0 (SPDX: `Apache-2.0`); see [`LICENSE`](LICENSE).

## Citation

Citation metadata is also provided in [`CITATION.cff`](CITATION.cff):

```bibtex
@misc{le_2026_muzychuk_ponomarenko_yip_2612_04430_sec1,
  author       = {Linh V. H. Le},
  title        = {Every direction graph is a CI-graph with respect to T ⋊ Z},
  year         = {2026},
  doi          = {10.5281/zenodo.24963031},
  url          = {https://doi.org/10.5281/zenodo.24963031}
}
```
