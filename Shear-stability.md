# 17. Shear-stability check

Design decision source: [DECISIONS.md §17](https://github.com/ColtonKawamura/SoftPack/blob/main/DECISIONS.md#17-shear-stability-check-december-2026).
Status: pre-release (`0.1.0-DEV`); the check is a benchmark, not part of the `pack()` interface.

## Summary

Not every packing that balances forces is linearly stable. [DagoisBohy2012] showed that soft-sphere packings compressed to a finite pressure can be *unstable to shear*: the energy has a negative direction under a shape change, so the packing is a saddle, not a minimum. Their test builds the Hessian of the whole system, particles **and** the box shape, and asks what the strain response is.

SoftPack reproduces the test as a benchmark (`benchmarks/shear_modulus.jl`). It takes a finished packing, assembles the extended Hessian from the `ContactTable` (normals, branches, $k_n$, $k_t$, lever arms, the sliding flag), eliminates the particle block, and grades the strain response with one of the paper's three verdicts:

| Verdict | Meaning (paraphrase of the paper's definitions) |
|---|---|
| **I** | proper: $G > 0$ in every strain direction |
| **II** | $G < 0$ in every strain direction |
| **III** | improper: $G$ changes sign with direction |

The run also records $\lambda_\text{min}$, the smallest eigenvalue of the extended Hessian, which answers a different question: whether the packing is a stable configuration at all. Of the 1325 packings that carry a verdict, **128 are type I yet have $\lambda_\text{min} \le 0$**: force-balanced, positive shear response, but not stable configurations, because the particle block itself is indefinite. "Converged" in SoftPack means forces and torques balance; it does not certify a minimum.

## The extended Hessian

Displacements of $N$ particles and the strain of the box are separate degrees of freedom. Writing $q$ for the particle displacements, $\varepsilon = \gamma e$ for a strain of amplitude $\gamma$ along a unit strain tensor $e$, and expanding the potential energy to second order,

$$
U \approx U_0 + \tfrac12 q^T K_0 q + q^T C \varepsilon + \tfrac12 \varepsilon^T K_s \varepsilon ,
$$

where $K_0$ is the ordinary particle Hessian, $C$ couples particle motion to strain, and $K_s$ is the strain block. The energy minimized over the particles at fixed strain gives the *reduced* (Schur-complement) strain block,

$$
K_\text{red} = K_s - C^T K_0^{-1} C ,
$$

and $G(e)$ is the Rayleigh quotient of that block along a unit strain tensor:

$$
G(e) = \frac{e^T K_\text{red} e}{V} .
$$

**SoftPack note.** $G(e)$ is a Rayleigh quotient, so it equals an eigenvalue only when $e$ is an eigenvector; what the verdicts use is the pair of extremes, because over all unit $e$ the minimum and maximum of $G(e)$ are the smallest and largest eigenvalues of $K_\text{red}$. Sampling strain angles would miss a sign change between samples; the eigenvalues cannot. The same block fixes the overall stability too: the extended Hessian has the inertia of $K_0$ plus the inertia of $K_\text{red}$, so with $K_0$ positive definite, $\lambda_\text{min} > 0$ exactly when $G > 0$ in every direction. The benchmark records both, and that implication holds on every row with a verdict (0 exceptions in 1325); as an identity it is an assembly check, not an empirical finding.

## Conventions

- $N$ is the number of particles **after the rattlers are removed**, as the paper's footnote defines it. Isostatic coordination is then $z_\text{iso} = 4 - 4/N$ in 2D and $6 - 6/N$ in 3D, and the paper's one excess contact is $z = z_\text{iso} + 2/N$, that is $N \Delta z^\text{CO} = 2$. **SoftPack choice**: the code and every table use this count.
- $G$ is the Supplemental Material's definition, $G = q^T K q / (\gamma^2 V)$ with $\gamma$ the amplitude along a unit strain tensor. With the orthonormal strain basis used here, $\varepsilon = \gamma e$, so $G(e) = e^T K_\text{red} e / V$; that is twice the engineering-shear modulus, because for a unit-Frobenius shear tensor the engineering shear strain is $\gamma_\text{eng} = 2 \varepsilon_{xy}$. **SoftPack note**: the factor is stated so the numbers cannot be misread, and the sign verdicts are unaffected by it.
- The paper writes the strain amplitude as $\gamma$; this wiki uses $\varepsilon$ for strain and reserves $\gamma$ for dashpot coefficients, per [Notation](Notation).
- A packing with $|\lambda_\text{min}| < 10^{-9}$ is **marginal**: it sits on a mechanism, not on a modulus, so its verdict is counted separately, not trusted. **SoftPack choice.**

## What the check covers

The run covers **2985 packings**:

| Block | Rows | Content |
|---|---|---|
| sweep | 2470 | every setting of the factorial benchmark sweep, via an `OBSERVER` hook on `benchmarks/factorial.jl` |
| paper | 515 | the paper's own grid: $N = 16 \ldots 1024$, $P = 10^{-6} \ldots 10^{-2}$ |

Of the 2985 rows, **1325 carry a verdict** (I 531, II 151, III 643). The others are 1220 `Walls` packings, where the box shape is not a degree of freedom of `pack()` so the extended Hessian does not exist, and 440 periodic rows with no contact network to test (stalled, refused by the nearest-image rule, or under $D+1$ particles).

Results on the paper grid, converged packings only, as the fraction with $G < 0$ along some direction, with the number of converged packings in parentheses:

| $N$ vs $P$ | $10^{-6}$ | $10^{-5}$ | $10^{-4}$ | $10^{-3}$ | $10^{-2}$ |
|---|---|---|---|---|---|
| 16 | 1.00 (20) | 1.00 (20) | 1.00 (20) | 0.95 (20) | 0.70 (20) |
| 32 | 1.00 (20) | 1.00 (20) | 0.95 (20) | 0.70 (20) | 0.50 (20) |
| 64 | 1.00 (18) | 0.95 (20) | 0.80 (20) | 0.30 (20) | 0.55 (20) |
| 128 | 1.00 (7) | 0.90 (20) | 0.65 (20) | 0.55 (20) | 0.15 (20) |
| 256 | - (0) | 0.33 (9) | 0.70 (10) | 0.60 (10) | 0.00 (10) |
| 512 | - (0) | 0.00 (1) | 0.50 (6) | 0.00 (8) | 0.00 (8) |
| 1024 | - (0) | - (0) | 0.00 (1) | 0.20 (5) | 0.00 (5) |

The fraction is one at the lowest pressure wherever converged data exists for $N \le 128$ (over 20, 20, 18 and 7 packings respectively) and falls with increasing $P$ and $N$: the paper's collapse against $N \Delta z^\text{CO} \to 2$. On the sweep, every periodic family contains improper packings; friction lowers the fraction.

## Failure modes and what they mean

- **`Walls` packings get no verdict.** The box shape is not a degree of freedom of `pack()` under walls, so the extended Hessian does not exist. They keep $z$ only.
- **Low pressure, large $N$ stalls.** At $P \le 10^{-4}$ and $N \ge 64$ a Float64 run can stall at the force floor before reaching the target pressure; a stalled run is not a packing at that pressure. **57 of the 515 paper runs stall**: 33 still carry a verdict, 24 have no contact network and none. The table above quotes the converged population, and a cell that moves with this choice ($N = 512$, $P = 10^{-5}$: $0.00$ over its single converged packing, against $0.75$ if the stalled runs are counted) is shown with both populations rather than hidden.
- **Sweep rows are interaction tests.** Many are nonconverged by construction and still carry a verdict, so the sweep's fractions include them; each page states which population it quotes.
- **Friction is an extension.** SoftPack's friction projects the stored tangential stretch onto the turning contact plane, which is not a gradient, so no potential Hessian exists for the implemented law. The frictional rows use the conservative spring model ($k_n n n^T + k_t J^T J$ with the lever arms) and are labelled as an extension beyond the paper. **SoftPack choice.**

## How the assembly is checked

`benchmarks/shear_modulus.jl selftest` gates all three blocks against finite differences of the code's own forces: $K_0$ to an achieved gap of $10^{-10}$ (2D and 3D), and $C$ and $K_s$ to achieved gaps of $1.8\times10^{-11}$ to $6.8\times10^{-11}$ on a 2D Hookean lattice and a 3D Mindlin lattice, with $K_s = g^T C$ from the affine map ($g$ is the particle displacements produced by a unit strain). The production options (`:sticking` spins, `:from_table` sliding, rattlers dropped) are asserted identical to the fully checked ones wherever nothing slides. Planted errors in $K_0$ or in the tangential coupling fail the gates.

## Sources

- **[DagoisBohy2012]** Simon Dagois-Bohy, Brian P. Tighe, Johannes Simon, Silke Henkes, Martin van Hecke (2012). *Soft-sphere packings at finite pressure but unstable to shear*. Physical Review Letters **109**, 095703. [doi:10.1103/physrevlett.109.095703](https://doi.org/10.1103/physrevlett.109.095703).
- The modulus definition and the extended Hessian follow the paper's Supplemental Material; the page and the benchmark header both state which convention each number uses.
