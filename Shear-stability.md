# 17. Shear-stability check

Design decision source: [DECISIONS.md §17](https://github.com/ColtonKawamura/SoftPack/blob/main/DECISIONS.md#17-shear-stability-check-december-2026).
Status: pre-release (`0.1.0-DEV`); the check is a benchmark, not part of the `pack()` interface.

## Summary

Not every packing that balances forces is linearly stable. Dagois-Bohy et al. showed that soft-sphere packings compressed to a finite pressure can be *unstable to shear*: the energy has a negative direction under a shape change, so the packing is a saddle, not a minimum. Their test builds the Hessian of the whole system — particles **and** the box shape — and asks whether the shear modulus in the worst strain direction is negative.

SoftPack reproduces the test as a benchmark (`benchmarks/shear_modulus.jl`). It takes a finished packing, assembles the extended Hessian from the `ContactTable` (normals, branches, $k_n$, $k_t$, lever arms, the sliding flag), eliminates the particle block, and grades the packing with one of the paper's three verdicts:

| Verdict | Meaning |
|---|---|
| **I** | proper: $G > 0$ in every strain direction |
| **II** | $G < 0$ in every strain direction |
| **III** | improper: $G$ changes sign with direction |

The paper's rule — no packing is stable ($\lambda_\text{min} > 0$) while some shear direction is unstable ($G < 0$) — is what the check tests. Across **1260** resolved periodic packings there are **zero** violations.

## The extended Hessian

Displacements of $N$ particles and the strain of the box are separate degrees of freedom. Writing $q$ for the particle displacements, $\epsilon$ for a strain applied along a unit direction $e$, and expanding the potential energy to second order,

$$
U \approx U_0 + \tfrac12 q^T K_0 q + q^T C \epsilon + \tfrac12 \epsilon^T K_s \epsilon ,
$$

where $K_0$ is the ordinary Hessian, $C$ couples particle motion to strain, and $K_s$ is the strain block. The energy minimized over the particles at fixed strain gives the *reduced* (Schur-complement) strain block,

$$
K_\text{red} = K_s - C^T K_0^{-1} C ,
$$

and the shear modulus per unit volume along $e$ is an eigenvalue of that block:

$$
G(e) = \frac{e^T K_\text{red} e}{V} .
$$

The verdicts come from the eigenvalues of $K_\text{red}$ alone: $G > 0$ everywhere iff $K_\text{red}$ is positive definite. Sampling strain angles would miss a sign change between samples; eigenvalues cannot.

## Conventions

- $N$ is the number of particles **after the rattlers are removed**, as the paper's own footnote defines it. Isostatic coordination is then $z_\text{iso} = 4 - 4/N$ in 2D and $6 - 6/N$ in 3D, and the paper's "one excess contact" is $z = z_\text{iso} + 2/N$, that is $N \Delta z^\text{CO} = 2$.
- $G$ is the Supplemental Material's definition, $G = q^T K q / (\gamma^2 V)$ with $\gamma$ the amplitude along a unit strain tensor. With the orthonormal strain basis used here that is twice the engineering-shear modulus; the paper's own axes use the same definition, and the factor is stated on the page so the numbers cannot be misread.
- A packing with $|\lambda_\text{min}| < 10^{-9}$ is **marginal**: it sits on a mechanism, not on a modulus, so its verdict is counted separately, not trusted.

## What the check covers

The run covers **2985 packings**:

| Block | Rows | Content |
|---|---|---|
| `grid` | 2470 | every setting of the factorial benchmark sweep, via an `OBSERVER` hook on `benchmarks/factorial.jl` |
| `paper` | 515 | the paper's own grid: $N = 16 \ldots 1024$, $P = 10^{-6} \ldots 10^{-2}$ |

Results on the paper grid (converged packings only): the fraction with $G < 0$ reaches $1.00$ at the lowest pressure for $N \le 128$ and falls with increasing $P$ and $N$ — the collapse against $N \Delta z^\text{CO} \to 2$ that the paper reports. On the sweep, every periodic family contains improper packings; friction lowers the fraction.

## Failure modes and what they mean

- **`Walls` packings get no verdict.** The box shape is not a degree of freedom of `pack()` under walls, so the extended Hessian does not exist. They keep $z$ only.
- **Low pressure, large $N$ stalls.** At $P \le 10^{-4}$ and $N \ge 64$ a Float64 run stalls at the force floor before reaching the target pressure; a stalled run is not a packing at that pressure. The paper-block rates quote the converged population, and the cells that move with this choice ($N = 512$, $P = 10^{-5}$: $0.00$ to $0.75$) are shown with both populations rather than hidden.
- **Sweep rows are interaction tests.** Many are nonconverged by construction and still carry a verdict, so the sweep's fractions include them; each page states which population it quotes.
- **Friction is an extension.** SoftPack's friction projects the stored tangential stretch onto the turning contact plane, which is not a gradient, so no potential Hessian exists for the implemented law. The frictional rows use the conservative spring model ($k_n n n^T + k_t J^T J$ with the lever arms) and are labelled as an extension beyond the paper.

## How the assembly is checked

`benchmarks/shear_modulus.jl selftest` gates all three blocks against finite differences of the code's own forces: $K_0$ to $10^{-10}$ (2D and 3D), and $C$ and $K_s$ to $1.8\text{–}6.8 \times 10^{-11}$ on a 2D Hookean lattice and a 3D Mindlin lattice, with $K_s = g^T C$ from the affine map. The production options (`:sticking` spins, `:from_table` sliding, rattlers dropped) are asserted identical to the fully checked ones wherever nothing slides. Planted errors in $K_0$ or in the tangential coupling fail the gates.

## Sources

- Simon Dagois-Bohy, Brian P. Tighe, Johannes Simon, Silke Henkes, Martin van Hecke, "Soft-sphere packings at finite pressure but unstable to shear", *Phys. Rev. Lett.* **109**, 095703 (2012). DOI [10.1103/PhysRevLett.109.095703](https://doi.org/10.1103/PhysRevLett.109.095703).
- The modulus definition and the extended Hessian follow the paper's Supplemental Material; the page and the benchmark header both state which convention each number uses.
