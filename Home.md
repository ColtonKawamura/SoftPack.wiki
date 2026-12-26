# SoftPack wiki

Full documentation of SoftPack's `pack()` design: one page per section of
[`DECISIONS.md`](https://github.com/ColtonKawamura/SoftPack/blob/main/DECISIONS.md). The design doc states each
decision with its call, its reasons and its sources. The wiki explains them: it
defines every symbol, derives every formula, works out the numbers for the defaults,
and gives the full citation for every source.

Status: pre-release (`0.1.0-DEV`). The engine in `src/` implements the interface these pages describe.

## Pages

| § | Page | What it covers |
|---|---|---|
| 0 | [Every default at a glance](Every-default-at-a-glance) | Every setting, its default and options, with links |
| 1 | [Interface and naming](Interface-and-naming) | `pack()`, keywords, `PackParameters`, naming rules |
| 2 | [Default packing](Default-packing) | Dimension, contact law, units, pressure, frictionless default |
| 3 | [Particle size distribution and length unit](Particle-size-distribution-and-length-unit) | Bidisperse mixture, diameter ratio, length unit |
| 4 | [Mass](Mass) | `EqualMass` and `Density`, effective masses |
| 5 | [Convergence criterion](Convergence-criterion) | Force, torque, pressure and kinetic-energy tests |
| 6 | [A packing that does not converge](A-packing-that-does-not-converge) | Time limits, restarts, restart files |
| 7 | [Algorithms and combinations](Algorithms-and-combinations) | FIRE and damped dynamics, allowed combinations, the `DampedDynamics` integrator |
| 7a | [Centered velocity Verlet](Centered-velocity-Verlet) | `DampedDynamics` integrator, the default |
| 7b | [Lagged velocity Verlet](Lagged-velocity-Verlet) | `DampedDynamics` integrator, dashpot on the half-step velocity |
| 7c | [Semi-implicit Euler](Semi-implicit-Euler-for-DampedDynamics) | `DampedDynamics` integrator, the cheapest |
| 8 | [Damping](Damping) | Contact dashpots, Stokes drag, critical damping, Rayleigh damping, mode decay |
| 9 | [Rattler rules](Rattler-rules) | Which particles are rattlers and how they are removed |
| 10 | [Reproducibility](Reproducibility) | Seeds and random-number generators |
| 11 | [Outputs](Outputs) | File formats, stored fields, snapshots and movies |
| 12 | [Time step](Time-step) | Collision time, step size, stability |
| 13 | [Friction models](Friction-models) | Cundall–Strack and Mindlin, friction coefficient, stiffness ratio |
| 14 | [FIRE settings](FIRE-settings) | The FIRE 2.0 algorithm and its parameters |
| 15 | [Roadmap](Roadmap) | Planned particle shapes (cylinders, user-defined) and what the design keeps open |
| 17 | [Shear-stability check](Shear-stability) | The PRL 2012 test, the extended Hessian, the three verdicts, and what the benchmark found |
| – | [Notation](Notation) | Every symbol, its meaning and units |
| – | [References](References) | Full citations for every source |

## Conventions

- **Notation** follows [notation.md](Notation). In particular, $\gamma$ is a dashpot
  coefficient (force per velocity), rates are $r$ and $a$, and $c$ is never damping.
- **Equations** are LaTeX, which GitHub renders: inline `$...$`, display `$$...$$`.
- **Sources** are cited by their key, for example [Somfai2005], with the full
  citation on each page and in [references.md](References).
- **Quotes** are copied verbatim from the sources' full texts and keep the sources'
  own symbols. Nothing inside quotation marks is paraphrased.
- **SoftPack choice** marks a decision with no literature source; **SoftPack note**
  marks our own derivation, estimate or unit conversion.

## Keeping the wiki current

This wiki is its own git repository
(`https://github.com/ColtonKawamura/SoftPack.wiki.git`). A change to section $N$ of
[`DECISIONS.md`](https://github.com/ColtonKawamura/SoftPack/blob/main/DECISIONS.md)
updates wiki page $N$ right after it lands on `main`, and [References](References) is
regenerated whenever `references.bib` changes.
