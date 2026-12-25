# Interactive 48×48 CPT Pauli-Spinor Operator & Honeycomb `t{4,3,4}` Laboratory

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25124078.svg)](https://doi.org/10.5281/zenodo.25124078)
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen.svg)](LICENSE)

**Archive DOI:** [10.5281/zenodo.25124078](https://doi.org/10.5281/zenodo.25124078) • **Licenses:** [MIT](LICENSE) (code) / [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) (Zenodo manuscripts) • **Author:** Tomáš Plass ([ORCID: 0009-0007-9927-3250](https://orcid.org/0009-0007-9927-3250))

A self-contained, browser-based IEEE-754 interactive laboratory and open-source verification suite for a self-adjoint $48 \times 48$ quaternionic CPT Pauli-spinor Hamiltonian on the 24-vertex Archimedean truncated cube ($\xi = \sqrt{2} - 1$) and the periodic truncated-cube-and-octahedron honeycomb `t{4,3,4}`.

👉 **[Launch Live Interactive Laboratory](https://tomasplass.github.io/truncated-cube/)**  
*(Runs locally in your browser via zero-dependency JavaScript; includes bilingual CZ/EN toggle, live 8-point self-test, and direct CSV/JSON export.)*

---

## Scientific Scope & Three-Layer Structure

To keep exact mathematical theorems strictly separated from heuristic physical mappings, the laboratory is organized into three explicitly tagged layers:

1. **Exact $48 \times 48$ Operator Algebra (Modules 1, 2, 4):** Direct IEEE-754 linear algebra and spectral decomposition of the symplectic class-AII operator ($\Theta^2 = -I_{48}$): Hermitian diagonalization, 24-fold Kramers degeneracy, Banach MOM-SCF fixed-point convergence, intra-cellular spin-position entanglement (Bell–CHSH witness), and path-weighted Wilson CKM/PMNS transport.
2. **Graph Geometry & `t{4,3,4}` Lattice Mechanics (Modules 3, 6):** Discrete de Rham cohomology ($d_1 d_0 = 0$, $b_1 = E - V + 1 = 13 = 3 \oplus 10$) and Peierls flux spectra on the 24-vertex 1-skeleton, plus non-affine $18 \times 18$ Bloch elastodynamics ($A_Z = 1$, $\nu = 0$ at $\tilde{\kappa}_\theta^* = 1/2$), 3D $O(\lvert q\rvert^4)$ $\mathrm{Cl}(5)$ Wilson–Dirac–Overlap bands, and a crystallographic audit of all 28 Grünbaum convex uniform 3D honeycombs.
3. **Heuristic Phenomenological Bridge ($v_{\mathrm{EW}}$) (Module 5) & Archived 4096D Data (Module 2):** Exploratory leading-order / tree-level mapping of dimensionless spectral invariants onto physical scales using a single dimensional anchor ($v_{\mathrm{EW}} = 246.22\text{ GeV}$) under a fixed discrete geometric ansatz (UI sliders serve for sensitivity testing around the canonical point). The 12-cell unitary Page curve ($2^{12} = 4096$ dimensions) is displayed from precomputed archived simulation data alongside live 2- and 3-cell transfer curves.

---

## Overview of the 6 Interactive Modules

| # | Module | Layer | Key Features |
|:-:|:---|:---|:---|
| 1 | **48×48 X-Ray & Banach Fixed Point** | `48×48 Algebra` | Interactive $48 \times 48$ matrix inspector across 5 regimes ($H_{\mathrm{nat}}, H_{\mathrm{vac}}, H_{\mathrm{wave}}, H_{\mathrm{eff}}^e, H_{\mathrm{eff}}^{\mathrm{joint}}$), synchronized 3D truncated cube, and live MOM-SCF contraction curves. |
| 2 | **Eigenstates (24×2), 3D Particles & CHSH** | `48×48 Algebra` | Live 24 Kramers doublet ladder, 3D vertex probability density $\sum \lvert\psi(u)\rvert^2$, single-particle Bell–CHSH contextuality table, and 2/3/12-cell quantum dynamics. |
| 3 | **Cohomology ($3 \oplus 10$) & Peierls Flux** | `Graph Geometry` | Exact $d_1^{\mathsf{T}} d_1$ and Hodge $L_{\mathrm{DEC}}$ spectra ($b_1 = 13$) and interactive $24 \times 24$ Peierls flux cage $A_{\mathrm{global}}(\varphi)$ for $\varphi \in [0^\circ, 60^\circ]$. |
| 4 | **Wilson CKM / PMNS & $\varphi_0$ Scanner** | `48×48 Algebra` | Path-weighted $H_{\mathrm{dist}}$ transport, live $\lvert V_{\mathrm{CKM}}\rvert$ and $\lvert U_{\mathrm{PMNS}}\rvert$ matrices, opposite $\delta_{\mathrm{CP}}$ quadrants (Q1 vs. Q3), and continuous $\varphi_0 \in [14^\circ, 25^\circ]$ adiabatic scan. |
| 5 | **Masses (2 Branches), Decays & Gravity** | `v_EW Bridge` | Side-by-side comparison of the spinor $H_{\mathrm{wave}}$ branch and geometric defect $\delta = 30^\circ$ branch, electroweak bosons, decay widths, and vacuum gravity $G_N^{\mathrm{vac}}$. |
| 6 | **Honeycomb `t{4,3,4}` Acoustics & Overlap** | `t{4,3,4} Lattice` | Interactive $\tilde{\kappa}_\theta$ elastodynamics ($A_Z = 1, \nu = 0$), 3D primitive 6-vertex unit cell, live 2D torsional wave-packet simulator, and audit of all 28 uniform 3D honeycombs. |

---

## Static Summary of Key Numerical Outputs

Because the web application computes all tables dynamically in the browser via JavaScript, the static tables below summarize the canonical IEEE-754 outputs for direct inspection.

### A. Exact Algebraic, Cohomological & Lattice Invariants (IEEE-754)

| Invariant / Identity | Computed Value | Target / Bound |
|:---|:---|:---|
| Hermiticity $\lVert H - H^\dagger \rVert_{\mathrm{F}}$ | `< 1e-14` | Exact (`0`) |
| Symplectic CPT $\lVert J_{48} H^* J_{48}^{\mathsf{T}} - H \rVert_{\mathrm{F}}$ (with $J_{48}^2 = -I_{48}$) | `< 1e-14` | Exact (`0`) |
| Max Kramers doublet split $\max \lvert E_{2p} - E_{2p-1} \rvert$ | `< 1e-13` | Exact (`0`) |
| UV tracelessness $\lvert \mathrm{Tr}(H_{\mathrm{nat}}) \rvert$ | `< 1e-14` | Exact (`0`) |
| Discrete de Rham $\lVert d_1 d_0 \rVert_{\mathrm{F}}$ and Bianchi $\lVert \sum_f d_1 \rVert$ | `< 1e-14` | Exact (`0`) |
| First Betti number & $O_h$ split $b_1(K_1)$ | $13 = 3\,(T_{1g}^{\mathrm{dip}}) \oplus 10$ | Exact (`13`) |
| Electron Bell–CHSH witness $B_{s_y, P_{\mathrm{inv}}}$ (on $H_{\mathrm{eff}}^e$) | `2.1711` | `> 2` (classical bound) |
| Elastodynamic lock `t{4,3,4}` at $\tilde{\kappa}_\theta^* = 1/2$ | `A_Z = 1, nu = 0, K/rho = 1/27` | Exact |

### B. Heuristic Leading-Order Bridge Benchmarks ($v_{\mathrm{EW}} = 246.22\text{ GeV}$, Spinor $H_{\mathrm{wave}}$ Branch)

*Note on physical interpretation:* The bridge formulas map discrete topological and Parseval invariants (such as the traceless Pauli spin-rotation fraction $f_{\mathrm{mag}}$ of the converged $e$-sector Hartree fixed point $H_{\mathrm{eff}}^e$) to leading-order / tree-level electroweak scales (with 1-loop dressing estimates where noted). Because a full multi-loop Standard Model renormalization-group evolution and scheme matching ($\overline{\mathrm{MS}}$ vs. effective $Z$-pole) are not yet derived from a continuum gauge action, sub-percent geometric offsets correspond to multi-$\sigma$ differences relative to high-precision electroweak measurements and are presented as heuristic structural benchmarks.

| Quantity | Live Code Output | Experimental Reference (PDG / CODATA) | Relative Offset (%) |
|:---|:---|:---|:---|
| $\sin^2\theta_W = 3 / (3 + 10)$ (combinatorial tree ratio) | `0.230769` | `0.23122 ± 0.00004` ($\overline{\mathrm{MS}}$ at $M_Z$) | `-0.19%` |
| $\alpha_{\mathrm{EM}}^{-1} = 2 / f_{\mathrm{mag}}(H_{\mathrm{eff}}^e)$ | `127.8654` | `127.951 ± 0.009` (at $M_Z$) | `-0.07%` |
| $\alpha_s = 15 \cdot \alpha_{\mathrm{EM}}$ | `0.11731` | `0.11790 ± 0.00090` (at $M_Z$) | `-0.50%` |
| $W^\pm$ boson mass $m_W$ (tree) | `80.3402 GeV` | `80.377 ± 0.012 GeV` | `-0.05%` |
| $Z^0$ boson mass $m_Z$ (tree / 1-loop $\Delta\rho$) | `91.6019 / 91.1978 GeV` | `91.1876 ± 0.0021 GeV` | `+0.45% / +0.011%` |
| Higgs boson mass $m_H$ (tree / archived 1-loop) | `125.7226 / 125.305 GeV` | `125.25 ± 0.17 GeV` | `+0.38% / +0.044%` |
| Charged-lepton Koide invariant $Q$ | `0.66676` | `2/3 ≈ 0.66667` | `+0.014%` |
| Bare vacuum gravity $G_N^{\mathrm{vac}}$ (SI, from $H_{\mathrm{vac}}$) | `6.6438e-11` | `6.67430e-11` | `-0.46%` |

---

## Independent Verification (Python / NumPy)

The standalone Python 3 / NumPy test suite below verifies with explicit `assert` checks all matrix, cohomological, and elastodynamic identities in Table A (rows 1–6 and 8, plus the exact Parseval fraction $f_{\mathrm{mag}}$; the single-particle electron Bell–CHSH witness in row 7 is audited directly in Module 2 and exported via **⬇ JSON Audit**):

1. Open the **[Live Lab](https://tomasplass.github.io/truncated-cube/)**, select any regime (e.g. `H_nat` or `H_eff^e`), and click **⬇ CSV 48×48** (downloads `H_nat_48x48.csv` or `H_eff_e_48x48.csv`).
2. Run the verification script:

```python
import numpy as np

fname = "H_eff_e_48x48.csv"  # or "H_nat_48x48.csv"
data = np.genfromtxt(fname, delimiter=",", skip_header=1, usecols=(0, 1, 2, 3))
H = np.zeros((48, 48), dtype=np.complex128)
for r, c, re, im in data:
    H[int(r) - 1, int(c) - 1] = re + 1j * im

# 1. Symplectic structure J48^2 = -I48, Hermiticity, CPT & Kramers degeneracy
J48 = np.block([[np.zeros((24, 24)), np.eye(24)], [-np.eye(24), np.zeros((24, 24))]])
assert np.array_equal(J48 @ J48, -np.eye(48)), "J48^2 != -I48"

herm_err = np.linalg.norm(H - H.conj().T, "fro")
cpt_err = np.linalg.norm(J48 @ H.conj() @ J48.T - H, "fro")
ev = np.linalg.eigvalsh(H)
kramers_err = np.max(np.abs(ev[1::2] - ev[0::2]))

assert herm_err < 1e-13, f"Hermiticity failed: {herm_err}"
assert cpt_err < 1e-13, f"Symplectic CPT failed: {cpt_err}"
assert kramers_err < 1e-12, f"Kramers degeneracy failed: {kramers_err}"
if "H_nat" in fname:
    assert abs(np.trace(H)) < 1e-13, f"UV tracelessness failed: {abs(np.trace(H))}"

# Parseval decomposition into scalar trace vs. traceless Pauli spin rotation (f_mag)
A_blk, B_blk = H[:24, :24], H[:24, 24:]
tr_A = A_blk[0::2, 0::2] + A_blk[1::2, 1::2]
tr_B = B_blk[0::2, 1::2] - B_blk[1::2, 0::2]
f_mag = 1.0 - 0.5 * (np.linalg.norm(tr_A)**2 + np.linalg.norm(tr_B)**2) / (
    np.linalg.norm(A_blk)**2 + np.linalg.norm(B_blk)**2
)

# 2. Discrete de Rham cohomology (d1 @ d0 = 0, closed 2-cycle Bianchi sum = 0, b1 = 13)
xi = np.sqrt(2.0) - 1.0
octs = [(sx, sy, sz) for sx in (1, -1) for sy in (1, -1) for sz in (1, -1)]
verts = np.array(
    [[sx * (xi if a == 0 else 1), sy * (xi if a == 1 else 1), sz * (xi if a == 2 else 1)]
     for sx, sy, sz in octs for a in range(3)],
    dtype=float,
)
edges = [
    (u, v) for u in range(24) for v in range(u + 1, 24)
    if abs(np.linalg.norm(verts[v] - verts[u]) - 2 * xi) < 1e-6
]
d0 = np.zeros((36, 24))
for ei, (u, v) in enumerate(edges):
    d0[ei, v], d0[ei, u] = 1.0, -1.0

# Consistently outward-oriented 14 faces (8 corner triangles + 6 axial octagons)
d1 = np.zeros((14, 36))
faces = (
    [([u for u in range(24) if tuple(np.sign(verts[u])) == os], np.array(os) / np.sqrt(3)) for os in octs]
    + [([u for u in range(24) if abs(verts[u, ax] - sf) < 1e-6], np.eye(3)[ax] * sf)
       for ax in range(3) for sf in (1.0, -1.0)]
)
edge_map = (
    {e: (i, 1.0) for i, e in enumerate(edges)}
    | {(v, u): (i, -1.0) for i, (u, v) in enumerate(edges)}
)
for fi, (fv, nrm) in enumerate(faces):
    ctr = verts[fv].mean(axis=0)
    e1 = (verts[fv[0]] - ctr) / np.linalg.norm(verts[fv[0]] - ctr)
    e2 = np.cross(nrm, e1)
    cyc = sorted(fv, key=lambda u: np.arctan2(np.dot(verts[u] - ctr, e2), np.dot(verts[u] - ctr, e1)))
    for k in range(len(cyc)):
        ei, sgn = edge_map[(cyc[k], cyc[(k + 1) % len(cyc)])]
        d1[fi, ei] = sgn

b1 = d0.shape[0] - np.linalg.matrix_rank(d0)
assert np.linalg.norm(d1 @ d0, "fro") < 1e-14, "d1 @ d0 != 0"
assert np.linalg.norm(d1.sum(axis=0)) < 1e-14, "Closed 2-cycle Bianchi sum != 0"
assert b1 == 13, f"Expected b1 = 13, got {b1}"

# 3. Elastodynamic lock of t{4,3,4} at kappa_tilde* = 0.5
kap = 0.5
c11 = 2 * (1 + 4 * kap) / (27 * (1 + 2 * kap))
c12 = (1 - 2 * kap) / (54 * (1 + 2 * kap))
az = 12 * kap * (1 + 2 * kap) / ((1 + 4 * kap) * (1 + 6 * kap))
nu = (1 - 2 * kap) / (5 + 14 * kap)
k_bulk = (c11 + 2 * c12) / 3
assert abs(az - 1.0) < 1e-15 and abs(nu) < 1e-15 and abs(k_bulk - 1 / 27) < 1e-15

print(
    f"PASS: Herm={herm_err:.2e}, CPT={cpt_err:.2e}, "
    f"Kramers={kramers_err:.2e}, |Tr|={abs(np.trace(H)):.2e}"
)
print(
    f"PASS: f_mag={f_mag:.8f} (2/f_mag={2.0 / f_mag:.4f}), "
    f"b1={b1}, A_Z={az:.1f}, nu={nu:.1f}, K/rho={k_bulk:.6f}"
)
```

---

## Citation & Licensing

If you use this software, matrix constructions, or verification scripts in your research, please use the **Cite this repository** button in the GitHub sidebar (powered by [`CITATION.cff`](CITATION.cff)) and cite the Zenodo archive:

- **Author:** Tomáš Plass ([ORCID: 0009-0007-9927-3250](https://orcid.org/0009-0007-9927-3250))
- **Archive DOI:** [10.5281/zenodo.25124078](https://doi.org/10.5281/zenodo.25124078)
- **Software & Source Code License (this repository):** [MIT License](LICENSE)
- **Manuscripts & Archival Preprints License (Zenodo):** [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/)

**[Version v2.0 (Unified 6-Module Lab, 1A–6D)](https://tomasplass.github.io/truncated-cube/index2.html)** (`index2.html`) — *Note: Due to the broad scope of this version, it has been only partially verified and may contain inaccuracies or minor inconsistencies.* Previous 3-layer version remains at [`index.html`](https://tomasplass.github.io/truncated-cube/).

Version v3.0 (Extended Unified Lab & Hadron–Nuclear Solvers, 1A–6D) (index3.html) — Note: Due to the expanded scope of this version, it has been only partially verified and may contain inaccuracies or minor inconsistencies. Previous versions remain at index2.html (v2.0) and index.html (v1.0).



