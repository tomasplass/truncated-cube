# Interactive 48×48 CPT Pauli-Spinor Operator & Honeycomb $t\{4,3,4\}$ Laboratory

[![DOI](https://img.shields.io/badge/Zenodo%20DOI-10.5281%2Fzenodo.25124078-blue)](https://doi.org/10.5281/zenodo.25124078)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](LICENSE)

A self-contained, browser-based IEEE-754 interactive laboratory and open-source verification suite for a self-adjoint $48 \times 48$ quaternionic CPT Pauli-spinor Hamiltonian on the 24-vertex Archimedean truncated cube ($\xi = \sqrt{2} - 1$) and the periodic truncated-cube-and-octahedron honeycomb $t\{4,3,4\}$.

👉 **[Launch Live Interactive Laboratory](https://tomasplass.github.io/truncated-cube/)**  
*(Runs 100% locally in your browser via zero-dependency JavaScript; includes bilingual CZ/EN toggle, live 8-point self-test, and direct CSV/JSON export.)*

---

## Scientific Scope & Three-Layer Structure

To keep exact mathematical results strictly separated from phenomenological hypotheses, the laboratory is organized into three explicitly tagged layers:

1. **Exact $48 \times 48$ Operator Algebra (Modules 1, 2, 4):** Direct IEEE-754 linear algebra and spectral decomposition of the symplectic class-AII operator ($\Theta^2 = -I_{48}$): Hermitian diagonalization, 24-fold Kramers degeneracy, Banach MOM-SCF fixed-point convergence, intra-cellular spin-position entanglement (Bell–CHSH witness), and path-weighted Wilson CKM/PMNS transport.
2. **Graph Geometry & $t\{4,3,4\}$ Lattice Mechanics (Modules 3, 6):** Discrete de Rham cohomology ($d_1 d_0 = 0$, $b_1 = E - V + 1 = 13 = 3 \oplus 10$) and Peierls flux spectra on the 24-vertex 1-skeleton, plus non-affine $18 \times 18$ Bloch elastodynamics ($A_Z = 1$, $\nu = 0$ at $\tilde{\kappa}_\theta^* = 1/2$), 3D $O(\vert{}q\vert{}^4)$ $\mathrm{Cl}(5)$ Wilson–Dirac–Overlap bands, and a crystallographic audit of all 28 Grünbaum convex uniform 3D honeycombs.
3. **Phenomenological Bridge ($v_{\text{EW}}$) (Module 5) & Archived 4096D Data (Module 2):** Dimensionful mapping of the dimensionless spectral invariants using a single electroweak scale anchor ($v_{\text{EW}} = 246.22\text{ GeV}$) with no continuous fitted parameters under the fixed discrete geometric ansatz (sliders in the UI serve for sensitivity and robustness testing around the canonical point). The 12-cell unitary Page curve ($2^{12} = 4096$ dimensions) is displayed from precomputed archived simulation data alongside live 2- and 3-cell transfer curves.

---

## Overview of the 6 Interactive Modules

| # | Module | Layer | Key Features |
|:-:|:---|:---|:---|
| 1 | **48×48 X-Ray & Banach Fixed Point** | `48×48 Algebra` | Interactive $48 \times 48$ matrix inspector across 5 regimes ($H_{\text{nat}}, H_{\text{vac}}, H_{\text{wave}}, H_{\text{eff}}^e, H_{\text{eff}}^{\text{joint}}$), synchronized 3D truncated cube, and live MOM-SCF contraction curves. |
| 2 | **Eigenstates (24×2), 3D Particles & CHSH** | `48×48 Algebra` | Live 24 Kramers doublet ladder, 3D vertex probability density $\sum \vert{}\psi(u)\vert{}^2$, single-particle Bell–CHSH contextuality table, and 2/3/12-cell quantum dynamics. |
| 3 | **Cohomology ($3 \oplus 10$) & Peierls Flux** | `Graph Geometry` | Exact $d_1^T d_1$ and Hodge $L_{\text{DEC}}$ spectra ($b_1 = 13$) and interactive $24 \times 24$ Peierls flux cage $A_{\text{global}}(\varphi)$ for $\varphi \in [0^\circ, 60^\circ]$. |
| 4 | **Wilson CKM / PMNS & $\varphi_0$ Scanner** | `48×48 Algebra` | Path-weighted $H_{\text{dist}}$ transport, live $\vert{}V_{\text{CKM}}\vert{}$ and $\vert{}U_{\text{PMNS}}\vert{}$ matrices, opposite $\delta_{\text{CP}}$ quadrants (Q1 vs. Q3), and continuous $\varphi_0 \in [14^\circ, 25^\circ]$ adiabatic scan. |
| 5 | **Masses (2 Branches), Decays & Gravity** | `v_EW Bridge` | Side-by-side comparison of the spinor $H_{\text{wave}}$ branch and geometric defect $\delta = 30^\circ$ branch, electroweak bosons, decay widths, and vacuum gravity $G_N^{\text{vac}}$. |
| 6 | **Honeycomb $t\{4,3,4\}$ Acoustics & Overlap** | `t{4,3,4} Lattice` | Interactive $\tilde{\kappa}_\theta$ elastodynamics ($A_Z = 1, \nu = 0$), 3D primitive 6-vertex unit cell, live 2D torsional wave-packet simulator, and audit of all 28 uniform 3D honeycombs. |

---

## Static Summary of Key Numerical Outputs

Because the web application computes all tables dynamically in the browser via JavaScript, the static tables below summarize the primary canonical outputs for immediate inspection.

### A. Exact Algebraic, Cohomological & Lattice Invariants (IEEE-754)

| Invariant / Identity | Computed Value | Target / Bound |
|:---|:---|:---|
| Hermiticity $\Vert{}H - H^\dagger\Vert{}_F$ & CPT $\Vert{}J_{48} H^* J_{48}^T - H\Vert{}_F$ | $< 10^{-14}$ | Exact ($0$) |
| Max Kramers doublet split $\max \vert{}E_{2p} - E_{2p-1}\vert{}$ | $< 10^{-13}$ | Exact ($0$) |
| UV tracelessness $\vert{}\mathrm{Tr}(H_{\text{nat}})\vert{}$ | $< 10^{-14}$ | Exact ($0$) |
| Discrete de Rham $\Vert{}d_1 d_0\Vert{}_F$ & Bianchi $\Vert{}\sum_f d_1\Vert{}$ | $0.00 \times 10^0$ | Exact ($0$) |
| First Betti number & $O_h$ split $b_1(K_1)$ | $13 = 3 (T_{1g}^{\text{dip}}) \oplus 10$ | Exact |
| Electron Bell–CHSH witness $B_{s_y, P_{\text{inv}}}$ | $2.1711$ | $> 2$ (classical bound) |
| Elastodynamic lock $t\{4,3,4\}$ at $\tilde{\kappa}_\theta^* = 1/2$ | $A_Z = 1,\ \nu = 0,\ K/\rho = 1/27$ | Exact |

### B. Phenomenological Bridge Benchmarks ($v_{\text{EW}} = 246.22\text{ GeV}$, Spinor $H_{\text{wave}}$ Branch)

| Observable | Model Output | Experimental Reference (PDG / CODATA) | Relative Deviation |
|:---|:---|:---|:---|
| $\sin^2\theta_W = 3 / (3 + 10)$ | $0.230769$ | $0.23122 \pm 0.00004$ | $-0.19\%$ |
| $\alpha_{\text{EM}}^{-1}(M_Z) = 2 / f_{\text{mag}}$ | $127.951$ | $127.951 \pm 0.009$ | $< 0.01\%$ |
| $\alpha_s(M_Z) = 15\,\alpha_{\text{EM}}(M_Z)$ | $0.11723$ | $0.11790 \pm 0.00090$ | $-0.57\%$ |
| $W^\pm$ boson mass $m_W$ | $80.38\text{ GeV}$ | $80.377 \pm 0.012\text{ GeV}$ | $+0.01\%$ |
| $Z^0$ boson mass $m_Z$ (tree / 1-loop) | $91.60\ /\ 91.20\text{ GeV}$ | $91.1876\text{ GeV}$ | $+0.45\%\ /\ +0.01\%$ |
| Higgs boson mass $m_H$ (tree / 1-loop) | $125.73\ /\ 125.31\text{ GeV}$ | $125.25 \pm 0.17\text{ GeV}$ | $+0.38\%\ /\ +0.04\%$ |
| Charged-lepton Koide invariant $Q$ | $0.66676$ | $2/3 \approx 0.66667$ | $+0.014\%$ |
| Bare vacuum gravity $G_N^{\text{vac}}$ (SI) | $6.643 \times 10^{-11}$ | $6.67430 \times 10^{-11}$ | $-0.46\%$ |

---

## Independent Verification (Python / NumPy)

You can verify any active $48 \times 48$ operator regime independently outside the browser:

1. Open the **[Live Lab](https://tomasplass.github.io/truncated-cube/)** and click **⬇ CSV 48×48** in the top toolbar (e.g., downloads `H_nat_48x48.csv`).
2. Run the following Python 3 / NumPy check:

```python
import numpy as np

data = np.genfromtxt("H_nat_48x48.csv", delimiter=",", skip_header=1, usecols=(0, 1, 2, 3))
H = np.zeros((48, 48), dtype=np.complex128)
for r, c, re, im in data:
    H[int(r) - 1, int(c) - 1] = re + 1j * im

J48 = np.block([[np.zeros((24, 24)), np.eye(24)], [-np.eye(24), np.zeros((24, 24))]])
ev = np.linalg.eigvalsh(H)

print("Hermiticity ||H - H^H||_F :", np.linalg.norm(H - H.conj().T))
print("CPT ||J48 H* J48^T - H||_F:", np.linalg.norm(J48 @ H.conj() @ J48.T - H))
print("|Tr(H)|                   :", abs(np.trace(H)))
print("Max Kramers pair split    :", np.max(np.abs(ev[1::2] - ev[0::2])))
