# 17. Shear-stability check

Design decision source: [DECISIONS.md §17](https://github.com/ColtonKawamura/SoftPack/blob/main/DECISIONS.md#17-shear-stability-check-december-2026).
Status: pre-release (`0.1.0-DEV`); the check is a benchmark, not part of the `pack()` interface.

## Summary

Not every packing that balances forces is linearly stable. [DagoisBohy2012] showed that soft-sphere packings compressed to a finite pressure can be *unstable to shear*: the energy has a negative direction under a shape change, so the packing is a saddle, not a minimum. Their test builds the Hessian of the whole system, particles **and** the box shape, and asks whether the shear modulus is negative along some strain direction.

SoftPack reproduces the test as a benchmark (`benchmarks/shear_modulus.jl`). It takes a finished packing, assembles the extended Hessian from the `ContactTable` (contact normals and branches, $k_n$ and $k_t$ the normal and tangential stiffnesses, the lever arms that turn a contact force into a torque, the sliding flag), eliminates the particle block, and grades the angular dependence $G(\theta)$ by one of the paper's three verdicts, quoted as the paper states them:

| Verdict | Meaning |
|---|---|
| **I** | truly jammed packings for which $G(\theta) > 0$ |
| **II** | improperly jammed packings for which $G(\theta) < 0$ |
| **III** | improperly jammed packings for which $G(\theta)$ becomes negative over an interval in $\theta$ |

The run also records $\lambda_\text{min}$, the smallest eigenvalue of the extended Hessian, which answers a different question: whether the packing is a stable configuration at all. Of the 1325 packings that carry a verdict, **128 are type I yet have $\lambda_\text{min} \le 0$**: force-balanced, positive shear response, but not stable configurations, because the particle block itself is not positive definite (indefinite or singular). "Converged" in SoftPack means forces and torques balance; it does not certify a minimum, and these rows come from the sweep's deliberately loose settings.

## The extended Hessian

Displacements of $N$ particles and the strain of the box are separate degrees of freedom. Writing $q$ for the particle displacements, $\varepsilon = \alpha e$ for a strain of amplitude $\alpha$ along a unit strain tensor $e$, and expanding the potential energy to second order,

$$
U \approx U_0 + \tfrac12 q^T K_0 q + q^T C \varepsilon + \tfrac12 \varepsilon^T K_s \varepsilon ,
$$

where $K_0$ is the ordinary particle Hessian, $C$ couples particle motion to strain, and $K_s$ is the strain block. **SoftPack note**: the energy minimized over the particles at fixed strain gives the *reduced* (Schur-complement) strain block,

$$
K_\text{red} = K_s - C^T K_0^{-1} C ,
$$

and $G(e)$ is $1/V$ times the Rayleigh quotient of that block along a unit strain tensor:

$$
G(e) = \frac{e^T K_\text{red} e}{V} .
$$

**SoftPack note.** $G(e)$ is a Rayleigh quotient scaled by $1/V$, so it equals an eigenvalue only when $e$ is an eigenvector; what the verdicts use is the pair of extremes, because over all unit $e$ the minimum and maximum of $G(e)$ are the smallest and largest eigenvalues of $K_\text{red}$. Sampling strain angles would miss a sign change between samples; the eigenvalues cannot.

The same block fixes the overall stability. With $K_0$ nonsingular on the space with translations projected out (Haynsworth inertia additivity), the extended Hessian has the inertia of $K_0$ plus the inertia of $K_\text{red}$; so with $K_0$ positive definite, $\lambda_\text{min} > 0$ exactly when $G > 0$ in every direction. The paper states the one-directional form, and that is what the benchmark measures: **$\lambda_\text{min} > 0$ implies $G > 0$ everywhere, and it holds on all 1325 rows with a verdict (0 exceptions)**. It is the paper's empty quadrant, "when $\lambda_\text{min} > 0$, $G$ is positive definite", and because it is an identity it serves as an assembly check. The 128 type-I rows at $\lambda_\text{min} \le 0$ lie outside the hypothesis, because their $K_0$ is not positive definite.

## Conventions

- $N$ is the count the paper's isostaticity formula uses. The paper's footnote [36] reads: "Here, N denotes the number of particles after a small fraction of non-force-bearing particles, or 'rattlers,' have been removed." Isostatic coordination is then $z_\text{iso} = 4 - 4/N$ in 2D and $6 - 6/N$ in 3D, and the paper's one excess contact is $z = z_\text{iso} + 2/N$, that is $N \Delta z^\text{CO} = 2$. **SoftPack choice**: the code and every table use this count.
- $G$ is the Supplemental Material's definition, which the paper states as $G = q^T K q / (\gamma^2 V)$ with $\gamma$ the amplitude along a unit strain tensor. With the orthonormal strain basis used here, $\varepsilon = \alpha e$, so $G(e) = e^T K_\text{red} e / V$; that is twice the engineering-shear modulus, because for a unit-Frobenius shear tensor the engineering shear strain is $\gamma_\text{eng} = 2 \varepsilon_{xy}$. **SoftPack note**: the factor is stated so the numbers cannot be misread, and the sign verdicts are unaffected by it.
- The paper writes the strain amplitude as $\gamma$; this wiki writes it $\alpha$ and reserves $\gamma$ for dashpot coefficients, per [Notation](Notation).
- A packing with $|\lambda_\text{min}| < 10^{-9}$ is **marginal**: it sits on a mechanism, not on a modulus, so its verdict is counted separately, not trusted. **SoftPack choice.**

## What the check covers

The run covers **2985 packings**:

| Block | Rows | Content |
|---|---|---|
| sweep | 2470 | every setting of the factorial benchmark sweep, via an `ATTEMPT_OBSERVER` hook on `benchmarks/factorial.jl` |
| paper | 515 | the paper's own grid: $N = 16 \ldots 1024$, $P = 10^{-6} \ldots 10^{-2}$ |

Of the 2985 rows, **1325 carry a verdict** (I 531, II 151, III 643). The others are 1220 `Walls` packings, where the box shape is not a degree of freedom of `pack()` so the extended Hessian does not exist, and 440 periodic rows with no contact network to test: some stalled, some refused because the nearest-image rule needs a box at least as large as twice the largest diameter, and some with fewer than $D+1$ particles in $D$ dimensions, where the packing cannot be rigid.

Results on the paper grid, converged packings only (a stalled run is not a packing at its target pressure), as the fraction with $G < 0$ along some direction, with the number of converged packings in parentheses:

| $N$ vs $P$ | $10^{-6}$ | $10^{-5}$ | $10^{-4}$ | $10^{-3}$ | $10^{-2}$ |
|---|---|---|---|---|---|
| 16 | 1.00 (20) | 1.00 (20) | 1.00 (20) | 0.95 (20) | 0.70 (20) |
| 32 | 1.00 (20) | 1.00 (20) | 0.95 (20) | 0.70 (20) | 0.50 (20) |
| 64 | 1.00 (18) | 0.95 (20) | 0.80 (20) | 0.30 (20) | 0.55 (20) |
| 128 | 1.00 (7) | 0.90 (20) | 0.65 (20) | 0.55 (20) | 0.15 (20) |
| 256 | - (0) | 0.33 (9) | 0.70 (10) | 0.60 (10) | 0.00 (10) |
| 512 | - (0) | 0.00 (1) | 0.50 (6) | 0.00 (8) | 0.00 (8) |
| 1024 | - (0) | - (0) | 0.00 (1) | 0.20 (5) | 0.00 (5) |

The fraction is one at the lowest pressure wherever converged data exists for $N \le 128$ (over 20, 20, 18 and 7 packings respectively) and decreases overall as $P$ and $N$ grow, but **it is not monotone**: $N = 64$ goes from 0.30 at $P = 10^{-3}$ to 0.55 at $10^{-2}$, $N = 256$ from 0.33 to 0.70 between $10^{-5}$ and $10^{-4}$, and several cells rest on $n \le 10$, where a single packing moves the fraction by 0.1. The paper's Fig. 4 plots this fraction against $N \Delta z^\text{CO}$ and reports the collapse against one excess contact; the benchmark's own figure does the same on the run page, and this table is the raw grid behind it.

On the sweep, the frictionless periodic families carry the instability and friction lowers it. Fractions over the verdict rows of each family ($n$ in parentheses), every population included because those rows are interaction tests:

| Family | $n$ | fraction with $G < 0$ |
|---|---|---|
| 3D Hookean, frictionless, periodic | 185 | 0.90 |
| 2D Hookean, frictionless, periodic | 729 | 0.63 |
| 3D Hookean, Cundall-Strack, periodic | 139 | 0.45 |
| 2D Hookean, Cundall-Strack, periodic | 158 | 0.28 |

The Hertzian families are smaller (under 40 verdict rows each) and are not tabulated here; the run page carries them.

## Failure modes and what they mean

- **`Walls` packings get no verdict.** The box shape is not a degree of freedom of `pack()` under walls, so the extended Hessian does not exist. They keep $z$ only. **SoftPack choice.**
- **Low pressure, large $N$ stalls.** At $P \le 10^{-4}$ and $N \ge 64$ a Float64 run can stall at the force floor before reaching the target pressure. **57 of the 515 paper runs stall**: 33 still carry a verdict, 24 have no contact network and none. **SoftPack choice**: the table above quotes the converged population.
- **What changes with the population.** Counting the 33 stalled runs that carry a verdict moves exactly four cells: $N = 256$, $P = 10^{-5}$ ($0.33 \to 0.40$); $N = 512$, $P = 10^{-5}$ ($0.00 \to 0.75$); $N = 512$, $P = 10^{-4}$ ($0.50 \to 0.62$); $N = 1024$, $P = 10^{-4}$ ($0.00 \to 0.40$). All four sit where the converged count is 1 to 9, so the table's dashes and this list are the honest summary of that corner.
- **Sweep rows are interaction tests.** Many are nonconverged by construction and still carry a verdict, so the sweep's fractions include them; each page states which population it quotes. **SoftPack choice.**
- **Friction is an extension.** SoftPack's friction projects the stored tangential stretch onto the turning contact plane, which is not a gradient, so no potential Hessian exists for the implemented law. The frictional rows use the conservative spring model ($k_n n n^T + k_t J^T J$ with the lever arms) and are labelled as an extension beyond the paper. **SoftPack choice.**

## How the assembly is checked

`benchmarks/shear_modulus.jl selftest` gates all three blocks against finite differences of the code's own forces: $K_0$ to an achieved gap of $10^{-10}$ (2D and 3D), and $C$ and $K_s$ to achieved gaps of $1.8\times10^{-11}$ to $6.8\times10^{-11}$ on a 2D Hookean lattice and a 3D Mindlin lattice, with $K_s = g^T C$ from the affine map ($g$ is the particle displacements produced by a unit strain). The production options (`:sticking` spins, `:from_table` sliding, rattlers dropped) are asserted identical to the fully checked ones wherever nothing slides. Planted errors in $K_0$ or in the tangential coupling fail the gates.

## Sources

- **[DagoisBohy2012]** Simon Dagois-Bohy, Brian P. Tighe, Johannes Simon, Silke Henkes, Martin van Hecke (2012). *Soft-sphere packings at finite pressure but unstable to shear*. Physical Review Letters **109**, 095703. [doi:10.1103/physrevlett.109.095703](https://doi.org/10.1103/physrevlett.109.095703).
- The modulus definition and the extended Hessian follow the paper's Supplemental Material; the verdict names and footnote [36] are quoted from the Letter, and the page and the benchmark header both state which convention each number uses.
