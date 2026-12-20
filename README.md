# Exact 4/3 Upper-Tail Law and Fractal Peak Directions Proven in Planar Last-Passage Percolation

**Author:** Dave Goel ([ORCID: 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (December 20, 2026)  
**Zenodo DOI (v1):** https://doi.org/10.5281/zenodo.25450421  
**Zenodo Concept DOI (latest):** https://doi.org/10.5281/zenodo.25450420  
**Timestamp Proofs:** [timestamps/](https://github.com/david44hello/paper_planar-lpp-sharp-upper-deviations/tree/main/timestamps)

## Abstract

Consider directed last-passage percolation on $\mathbb{Z}^2$ with independent, identically distributed continuous nonnegative vertex weights having a finite exponential moment. Recent manuscripts establish the directed landscape limit in a fixed interior direction and local Hölder curvature under an additional upper-tail condition. We prove strictly positive locally Hölder continuous curvature without that condition and give an independent directed landscape limit uniform on compact intervals of interior directions, including convergence of all one-point moments, geodesics, and KPZ fixed point evolutions. From these uniform estimates we establish the sharp $4/3$ right-tail moderate-deviation rate: in GUE Tracy–Widom units, $\log \mathbb{P}(X_n(\theta) > t) \sim -(4/3)t^{3/2}$ uniformly for $t \to \infty$ with $t = o(n^{2/3})$ and uniformly over compact interior direction intervals. In a common environment, on every nontrivial compact interval of interior directions the angular maximum scales as $4^{-2/3}(\log n)^{2/3}$, the set of directions where $\limsup_{n\to\infty} X_n(\theta)/(\log n)^{2/3} \ge x$ has almost sure Hausdorff dimension $1 - 4x^{3/2}$ for $0 < x \le 4^{-2/3}$ (containing a dense $G_\delta$ subset of dimension zero at $x = 4^{-2/3}$, and empty above it), whereas in each fixed direction $\limsup_{n\to\infty} X_n(\theta)/(\log\log n)^{2/3} = (3/4)^{2/3}$ almost surely.

## Contents

- `paper/planar_lpp_sharp_upper_deviations_v1.pdf` — Version `v1` preprint (86 pages, US Letter, `amsart`).
- `paper/planar_lpp_sharp_upper_deviations_v1.tex` — Standalone LaTeX source.
- `timestamps/` — Cryptographic timestamp proofs (RFC 3161 and OpenTimestamps).

## Rights

All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-20 12:21:50 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980926** (`2026-12-20 12:37:44 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
