# 2. Default packing

Design decision source: [DECISIONS.md §2](https://github.com/ColtonKawamura/SoftPack/blob/main/DECISIONS.md#2-default-packing).
Status: pre-release (`0.1.0-DEV`); the engine in `src/` implements the settings on this page.

## Summary

`pack()` with no arguments makes a two-dimensional packing of 256 frictionless disks:
a 50:50 mixture of two diameters in the ratio 1.4, with Hookean (linear spring)
contacts of stiffness 1, compressed until the contact pressure is $10^{-4}$, and
relaxed with the FIRE minimizer. It starts from random, non-touching particles at packing
fraction 0.25 in a periodic box and shrinks the box isotropically, minimizing after every
step, until the pressure reaches the target. The reference diameter (the small diameter here), the contact stiffness and the
reference mass are the units of length, force and mass. The target pressure is then a
pure number, and it says how deeply the particles overlap: about $10^{-4}$ of a
diameter. This page defines the contact law, the packing fraction, the contact number
and the pressure; derives how pressure, contact force, overlap and distance to jamming
are related; and works out the numbers for the defaults.

## Settings

---

### `pack(dimension = …)`

```julia
pack(                # run the packing
    dimension = 2,   # 2D packing of disks (default)
)                    # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `dimension = 2` **(default)** — two-dimensional packing of disks.
  - For details, see [Two dimensions](#two-dimensions).

**SoftPack choice.** 2D packings are the cheapest to make and to check by eye. The bidisperse mixture below is the standard 2D model from the jamming literature [OHern2003]. Use `3` for three-dimensional sphere packings; the pressure unit, mass shape, and isostatic contact number all change ([§3](Particle-size-distribution-and-length-unit)).

---

### `pack(particles_number = …)`

```julia
pack(                         # run the packing
    particles_number = 256,   # number of particles (default)
)                             # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `particles_number = 256` **(default)** — number of particles.
  - For details, see [256 particles](#256-particles).

**SoftPack choice.** Small enough that `pack()` with no arguments finishes in seconds, and within the range of jamming studies: [OHern2003] "We have studied the finite-size effects by varying the number of particles in the sample between 4 < N < 4096 in 2D and 3D." At $\varphi = 0.84$ the default box is about 18.8 small diameters on a side; finite-size effects are large, so production runs should set `particles_number`.

---

### `pack(particles_size_distribution = …)`

```julia
pack(                                           # run the packing
    particles_size_distribution = Bidisperse(   # 50:50 mixture of two diameters (default)
        diameter_small = 1.0,                   # small diameter; the length unit (default)
        ratio_diameter = 1.4,                   # large diameter divided by small diameter (default)
        fraction_small = 0.5,                   # number fraction of small particles (default)
    ),                                          # end of Bidisperse call
)                                               # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `particles_size_distribution = Bidisperse(...)` **(default)** — 50:50 mixture (by number) of two disk diameters; the small diameter is the length unit.
  - For details, see [Bidisperse mixture](#bidisperse-mixture) and [§3](Particle-size-distribution-and-length-unit).
- `diameter_small = 1.0` **(default)** — small diameter, the length unit $d = 1$.
- `ratio_diameter = 1.4` **(default)** — ratio of large to small diameter.
- `fraction_small = 0.5` **(default)** — number fraction of small particles.

[OHern2003]: "In our two-dimensional (2D) simulations, we have used 50-50 mixtures of particles with a size ratio of 1.4 in order to prevent crystallization." All distribution settings and their moments are on [§3](Particle-size-distribution-and-length-unit). Alternatives: `UniformPolydisperse(...)`, `Monodisperse(...)`.

---

### `pack(law_contact = …)`

```julia
pack(                        # run the packing
    law_contact = Hookean(   # harmonic contact law (default)
        stiffness = 1.0,     # spring constant k, the force unit (default)
    ),                       # end of Hookean call
)                            # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `law_contact = Hookean(...)` **(default)** — Hookean (harmonic) contact law, $\alpha = 2$: energy $U = \tfrac12 k\delta^2$, force $f = k\delta$, constant contact stiffness $k_n = k$.
  - For details, see [Hookean contacts](#hookean-contacts) and [Stiffness 1 and the units](#stiffness-1-and-the-units).
- `stiffness = 1.0` **(default)** — spring constant $k$, the force unit,

$$f(\delta) = k\,\delta, \qquad k_n = k$$

**SoftPack choice.** The exponents follow the jamming standard: [OHern2003] study both $\alpha = 2$ (harmonic springs) and $\alpha = 5/2$ (Hertz interactions). Hookean is the default because $k_n = k$ is constant: the collision time, the time step, and the contact-damping ratio are fixed for the whole run. Setting $k = 1$ makes the stiffness the force unit; the dimensionless target pressure $\hat P = P/(k\,d^{\alpha-D})$ then equals the typical overlap in units of $d$. Alternative: `Hertzian(stiffness = 1.0)` with $\alpha = 5/2$.

---

### `pack(friction_model = …)`

```julia
pack(                           # run the packing
    friction_model = nothing,   # frictionless contacts (default)
)                               # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `friction_model = nothing` **(default)** — frictionless contacts; only normal elastic forces act between particles.
  - For details, see [Frictionless contacts](#frictionless-contacts) and [§13](Friction-models).

**SoftPack choice.** FIRE on a frictionless packing has a well-defined end state (a stationary point of the energy, a minimum unless it is a saddle that [`RestartTest`](Convergence-criterion#restarttest) can detect) and known geometric checks: the jamming packing fraction and $z \to 4$ in 2D ([Isostatic contact numbers](Default-packing#isostatic-contact-numbers)). Frictional packings depend on the preparation path ([§7](Algorithms-and-combinations)). Friction models are on [§13](Friction-models).

---

### `pack(target = …)`

```julia
pack(                          # run the packing
    target = Pressure(1e-4),   # compress until the contact pressure reaches 1e-4 (default)
)                              # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `target = Pressure(1e-4)` **(default)** — compress until the contact (virial) pressure reaches $P = 10^{-4}$ in units of $k$ (2D) or $k/d$ (3D),

$$P = \frac{1}{D\,\Omega}\sum_{c} f_n^{c}\,\ell^{c}$$

**SoftPack choice.** Near jamming but high enough to converge quickly. At $P = 10^{-4}$ the typical overlap is about $10^{-4}$ of a diameter (Hookean). Frictional studies span pressures from $10^{-6}$ to $10^{-3}$ [Henkes2010] (Hertz–Mindlin contacts, different pressure unit). The pressure must end within `tolerance_pressure` ($10^{-4}$ relative) of the target: $|P - 10^{-4}| \le 10^{-8}$ ([§5](Convergence-criterion)).

---

### `pack(boundary = …)`

```julia
pack(                       # run the packing
    boundary = Periodic(),  # periodic square (2D) or cube (3D) box (default)
)                           # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `boundary = Periodic()` **(default)** — the box is a square (2D) or a cube (3D) with periodic boundaries.
  - For details, see [Periodic boundaries](#periodic-boundaries) and, for the non-periodic option, [Walls](#walls).

**SoftPack choice.** The box is always a square or a cube, and every compression step scales every side by the same factor, so the compression is isotropic: no change of aspect and no shear. Periodic boundaries leave no surface layer: [Agnolin2007] "enclosed in a cubic or parallelipipedic cell with periodic boundary conditions".

---

### `pack(initial_state = …)`

```julia
pack(                             # run the packing
    initial_state = Dilute(       # random start in which no particles touch (default)
        fraction_packing = 0.25,  # starting packing fraction (default)
    ),                            # end of Dilute call
)                                 # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `initial_state = Dilute(...)` **(default)** — start from random particles at rest, none of them touching.
- `fraction_packing = 0.25` **(default)** — the starting packing fraction $\varphi_0$, which sets the box side $L_0$,

$$L_0 = \left(\frac{1}{\varphi_0}\sum_{i=1}^{N} v(d_i)\right)^{1/D}.$$

**SoftPack choice.** Low enough that every particle is placed quickly without an overlap: at 0.25 the 256 default particles needed about 2 trials each ([Dilute start](#dilute-start)). A loose start is the usual one: [Agnolin2007] "Numerical samples are most often produced by compression of an initially loose configuration (a granular gas) in which the grains do not touch."

---

### `pack(protocol = …)`

```julia
pack(                                 # run the packing
    protocol = IsotropicCompression(  # shrink the box in isotropic steps (default)
        strain_step = 1e-2,           # the box side shrinks by 1% per step (default)
    ),                                # end of IsotropicCompression call
)                                     # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `protocol = IsotropicCompression(...)` **(default)** — shrink the box and every position by the same factor, minimize, and repeat until the pressure is within `tolerance_pressure` of the target.
- `strain_step = 1e-2` **(default)** — the relative shrink $\epsilon$ of the box side in the first step, halved after every overshoot of the pressure,

$$L = (1 - \epsilon)\,L_a, \qquad \mathbf r_i = (1 - \epsilon)\,\mathbf r_{a,i}.$$

**SoftPack choice.** The rule needs only the target and the tolerance ([Isotropic compression](#isotropic-compression)).

---

### `pack(mass_rule = …)`

```julia
pack(                             # run the packing
    mass_rule = EqualMass(1.0),   # every particle has mass 1 (default)
)                                 # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `mass_rule = EqualMass(1.0)` **(default)** — give every particle the same mass $m = 1$, the mass unit $m_\text{ref}$; the time unit follows as,

$$\tau = \sqrt{\frac{m_\text{ref}}{k}} = 1$$

**SoftPack choice.** Equal unit mass completes the reduced unit system: with $d = 1$, $k = 1$, and $m = 1$, every other unit has value 1 as well. Mass does not enter the force-balance equations of a static packing, but mass ratios change which packing an inertial algorithm reaches ([§4](Mass)).

---

### `pack(convergence_criteria = …)`

```julia
pack(                                       # run the packing
    convergence_criteria = RelativeForce(   # stop on force balance (default)
        tolerance_force = 1e-8,             # force residual relative to the mean contact force (default)
    ),                                      # end of RelativeForce call
)                                           # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `convergence_criteria = RelativeForce(...)` **(default)** — stop when every particle's net elastic force is small relative to the mean contact force.
  - The pressure within `tolerance_pressure` of the target is checked after it, for every `convergence_criteria` option ([protocol](#packprotocol--)).
  - For details, see [§5 Convergence criterion](Convergence-criterion).
- `tolerance_force = 1e-8` **(default)** — force residual threshold relative to $\langle f_n\rangle$,

$$\max_i \left|\mathbf F_i\right| < \epsilon_F\,\langle f_n\rangle$$

Provisional **SoftPack choice**, to be timed on frictional packings. The [Agnolin2007] and [Gilabert2007] papers use $10^{-4}$; the tighter value resolves individual contact forces to about $10^{-6}\langle f_n\rangle$. Full derivation, options, and worked numbers on [§5](Convergence-criterion).

---

### `pack(algorithm = …)`

```julia
pack(                     # run the packing
    algorithm = FIRE(),   # minimize with FIRE (default)
)                         # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE()` **(default)** — minimize with the [Fast Inertial Relaxation Engine](FIRE-settings).
  - For details, see [FIRE](#fire) and [§14](FIRE-settings).

**SoftPack choice.** FIRE typically reaches a minimum in thousands of steps [Bitzek2006, Guenole2020]. `DampedDynamics()` is the alternative ([§7](Algorithms-and-combinations), [§8](Damping)). FIRE's own settings are on [§14](FIRE-settings).

---

### `pack(seed = …)`

```julia
pack(           # run the packing
    seed = 1,   # random seed (default)
)               # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `seed = 1` **(default)** — integer seed for the random number generator that sets the initial particle positions; makes `pack()` deterministic by default.
  - For details, see [§10 Reproducibility](Reproducibility).

**SoftPack choice.** A fixed seed gives reproducible results out of the box. Pass a different integer for independent packings; two calls with different seeds explore the population of jammed states.

---

### `pack(rattlers_criteria = …)`

```julia
pack(                                   # run the packing
    rattlers_criteria = ContactCount(   # remove particles with too few contacts (default)
        use_cone_test = true,           # also remove two-contact particles whose friction cones cannot hold them (default)
    ),                                  # end of ContactCount call
)                                       # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `rattlers_criteria = ContactCount(...)` **(default)** — repeatedly remove particles with fewer than $D + 1$ contacts when frictionless, or fewer than 2 when frictional ($D$ the dimension).
  - For details, see [§9 Rattler rules](Rattler-rules).
- `use_cone_test = true` **(default)** — also remove any two-contact particle whose friction cones cannot hold it.

**SoftPack choice.** Rattlers float inside the packing with no load-bearing contacts; removing them before computing $z$ recovers the isostatic value $z \to 2D$. In the probe packing of [§5](Convergence-criterion) (2D, $P = 10^{-4}$, 256 particles), 13 particles are rattlers. The full rule and alternatives (`TwoContact`, `ForceFloor`, `Unresolved`, `nothing`) are on [§9](Rattler-rules).

---
## Model

### Particles, box and overlap

- $N$ particles (`particles_number`) in a box of area (2D) or volume (3D) $\Omega$, periodic by default ([Boundary, start and compression](#boundary-start-and-compression)); the design doc writes this $V$.
- $D$ is the dimension (`dimension`).
- Particle $i$ has center $\mathbf r_i$, diameter $d_i$ and radius $R_i = d_i/2$.
- The small diameter of the default mixture is $d$, the length unit.
- $r_{ij}$ is the distance between the centers of $i$ and $j$, measured to the nearest periodic image.
- The **overlap** is

$$\delta_{ij} = \frac{d_i + d_j}{2} - r_{ij}.$$

- $i$ and $j$ are **in contact** when $\delta_{ij} > 0$.
- $N_c$ is the number of contacts, and the **contact number** (contacts per particle) is

$$z = \frac{2N_c}{N},$$

  the factor 2 because each contact belongs to two particles.
  - Once rattlers are removed ([§9](Rattler-rules)), $z$ is counted over the remaining particles.
- $\hat{\mathbf n}\_{ij} = (\mathbf r_j - \mathbf r_i)/r_{ij}$ is the unit normal from
  $i$ to $j$.

### Contact law

While $\delta > 0$, a contact stores the elastic energy and carries the repulsive
normal force

$$U(\delta) = \frac{k}{\alpha}\,\delta^{\alpha}, \qquad f = -\frac{dU}{dr_{ij}} = k\,\delta^{\alpha-1},$$

both zero for $\delta \le 0$. $k$ is the `stiffness` and $\alpha$ the exponent of the
law. The force on $i$ from $j$ is $-f\,\hat{\mathbf n}\_{ij}$: it pushes $i$ away from
$j$. The **contact stiffness** is the slope of the force law,

$$k_n(\delta) = \frac{df}{d\delta} = (\alpha - 1)\,k\,\delta^{\alpha-2}.$$

| Law | Setting | $\alpha$ | $U(\delta)$ | $f(\delta)$ | $k_n(\delta)$ |
|---|---|---|---|---|---|
| Hooke | `Hookean(stiffness = 1.0)` (default) | 2 | $\tfrac12 k\delta^2$ | $k\delta$ | $k$ |
| Hertz | `Hertzian(stiffness = 1.0)` | 5/2 | $\tfrac25 k\delta^{5/2}$ | $k\delta^{3/2}$ | $\tfrac32 k\delta^{1/2}$ |

### Boundary, start and compression

- The box has side $L$ and area or volume $\Omega = L^{D}$.
- With `Periodic()`, a particle that leaves one side comes back in on the opposite side, and distances use the nearest periodic image.
- With `Walls()`, each of the $2D$ sides of the box is a flat, rigid wall.
- A particle with its center a distance $h$ from a wall overlaps the wall by $\delta = d_i/2 - h$.
  - It is in contact with the wall when $\delta > 0$.
  - The wall force is the contact law of [Contact law](#contact-law) with this $\delta$, along the wall normal.
- The **accepted state** of the compression is the box side $L_a$ and the positions $\mathbf r_{a,i}$ of the last trial whose pressure was below the band.
- The **band** is $\lvert P - P_\text{target}\rvert \le \epsilon_P\,P_\text{target}$, with $\epsilon_P$ = `tolerance_pressure`.
- One **step** of strain $\epsilon$ sets $L = (1 - \epsilon)\,L_a$ and $\mathbf r_i = (1 - \epsilon)\,\mathbf r_{a,i}$ and then minimizes at that $L$.

### Packing fraction

The packing fraction is the particles' total area (2D) or volume (3D) over the box's,

$$\varphi = \frac{1}{\Omega}\sum_{i=1}^{N} v(d_i), \qquad v(d) = \frac{\pi d^2}{4} \ (D = 2), \qquad v(d) = \frac{\pi d^3}{6} \ (D = 3).$$

Each particle counts with its full size, so the small lens where two particles overlap
is counted twice. For equal particles one contact's lens is about
$1.2\,(\delta/d)^{3/2}$ of a disk's area in 2D and $1.5\,(\delta/d)^{2}$ of a sphere's
volume in 3D: about $10^{-6}$ of a disk at $\delta = 10^{-4}d$ (**SoftPack note**,
computed from the circle-overlap and spherical-cap formulas).

### Stress and pressure

SoftPack's pressure is the **contact (virial) pressure from the elastic contact forces
only**. For each contact $c$ between $i$ and $j$, let
$\boldsymbol\ell^{c} = \mathbf r_i - \mathbf r_j$ (nearest image), of length
$\ell^{c} = r_{ij}$, and let $\mathbf f^{c}$ be the elastic force on $i$ from $j$. The
static stress tensor and the pressure are

$$\sigma_{ab} = \frac{1}{\Omega}\sum_{c} f^{c}_{a}\,\ell^{c}_{b}, \qquad P = \frac{1}{D}\operatorname{tr}\boldsymbol\sigma = \frac{1}{D\,\Omega}\sum_{c}\mathbf f^{c}\cdot\boldsymbol\ell^{c} = \frac{1}{D\,\Omega}\sum_{c} f_n^{c}\,\ell^{c},$$

with $a, b$ Cartesian indices and $f_n^{c}$ the normal force magnitude ($f$ above). A
repulsive force points along $\boldsymbol\ell^{c}$, so $P > 0$ under compression.
(Tensor indices are $a$, $b$ here because $\alpha$ is the contact-law exponent.)

The general average-stress formula, [Agnolin2007] Eq. (8), also has a kinetic term,

$$\sigma_{ab} = \frac{1}{\Omega}\left(\sum_i m_i\,v_{i,a}\,v_{i,b} + \sum_{i<j} F_{ij,a}\,r_{ij,b}\right),$$

with $m_i$, $\mathbf v_i$ the particles' masses and velocities and $\mathbf F_{ij}$,
$\mathbf r_{ij}$ the contact force and center-to-center vector of the pair. SoftPack's
target drops the kinetic term and any dashpot forces (see
[Target pressure](#target-pressure)). The arXiv text of Eq. (8) prints the second
index of $r_{ij}$ as $(\alpha)$; the off-diagonal components need $(\beta)$ ($b$
here), as the design doc writes it.

### Units

SoftPack's reduced units are the reference diameter $d_\text{ref} = 1$ (the small diameter of the default mixture, [§3](Particle-size-distribution-and-length-unit)), the stiffness $k = 1$ and
the reference mass $m_\text{ref} = 1$ ([§4](Mass#reference-mass)). Every other unit follows from these
three by dimensional analysis (**SoftPack note**):

| Quantity | Unit, Hookean ($\alpha = 2$) | Unit, any $\alpha$ |
|---|---|---|
| length | $d$ | $d$ |
| force | $k\,d$ | $k\,d^{\alpha-1}$ |
| energy | $k\,d^{2}$ | $k\,d^{\alpha}$ |
| pressure (force per $\text{length}^{D-1}$) | $k\,d^{2-D}$: $k$ in 2D, $k/d$ in 3D | $k\,d^{\alpha-D}$ |
| time | $\tau = \sqrt{m_\text{ref}/k}$ | $\sqrt{m_\text{ref}\,d^{2-\alpha}/k}$ |

With $d_\text{ref} = k = m_\text{ref} = 1$ (the table writes $d$ and $m$ for them) every one of these units has the value 1, so the numbers do not
change; the table says what a number means.

## Derivations

### Force and stiffness from the potential

The overlap falls as the centers move apart, $d\delta/dr_{ij} = -1$, so

$$f = -\frac{dU}{dr_{ij}} = -\frac{dU}{d\delta}\,\frac{d\delta}{dr_{ij}} = k\,\delta^{\alpha-1}, \qquad k_n = \frac{df}{d\delta} = (\alpha-1)\,k\,\delta^{\alpha-2}.$$

Hooke ($\alpha = 2$): $f = k\delta$ and $k_n = k$ at every overlap. Hertz
($\alpha = 5/2$): $f = k\delta^{3/2}$ and $k_n = \tfrac32 k\delta^{1/2}$, which grows
as the contact is compressed. Checked by finite differences of $U$ for both laws
(**SoftPack note**).

### O'Hern's potential and SoftPack's single stiffness

[OHern2003] (their Eq. 1) write the same family of laws as

$$V(r_{ij}) = \frac{\epsilon}{\alpha}\left(1 - \frac{r_{ij}}{\sigma_{ij}}\right)^{\alpha} \quad \text{for } r_{ij} < \sigma_{ij}, \qquad V = 0 \text{ otherwise},$$

with $\sigma_{ij}$ "the sum of the radii of particles i and j", so
$1 - r_{ij}/\sigma_{ij} = \delta_{ij}/\sigma_{ij}$ and

$$f = -\frac{dV}{dr_{ij}} = \frac{\epsilon}{\sigma_{ij}}\left(\frac{\delta_{ij}}{\sigma_{ij}}\right)^{\alpha-1} = \frac{\epsilon}{\sigma_{ij}^{\alpha}}\,\delta_{ij}^{\alpha-1}.$$

Their effective stiffness is $\epsilon/\sigma_{ij}^{\alpha}$: equal to SoftPack's $k$
(with $k = \epsilon$) for a pair of small particles ($\sigma_{ij} = d = 1$), and smaller
for larger pairs. For the default mixture (**SoftPack note**, checked numerically):

| Pair | $\sigma_{ij}$ | O'Hern stiffness / $k$, Hooke | O'Hern stiffness / $k$, Hertz |
|---|---|---|---|
| small–small | 1.0 | 1.000 | 1.000 |
| small–large | 1.2 | 0.694 | 0.634 |
| large–large | 1.4 | 0.510 | 0.431 |

SoftPack gives every pair the same $k$ (**SoftPack choice**, see
[Hookean contacts](#hookean-contacts)), so its large–large contacts are about twice as
stiff as O'Hern's.

### Pressure with walls

With `Walls()` and a converged minimization every particle is in force balance, so $\sum_i \mathbf r_i\cdot\mathbf F_i = 0$, with the origin in a corner of the box.

- A pair contact contributes $(\mathbf r_i - \mathbf r_j)\cdot\mathbf f_{ij} = f_n^{c}\,\ell^{c}$, since $\mathbf f_{ji} = -\mathbf f_{ij}$.
- A contact with a lower wall contributes $f_n^{c}\,h^{c}$, and one with an upper wall contributes $-f_n^{c}\,(L - h^{c})$.
- Writing $F_a$ for the total force of the upper wall on axis $a$, the sum gives

$$\sum_{\text{pairs}} f_n^{c}\,\ell^{c} + \sum_{\text{walls}} f_n^{c}\,h^{c} = L\sum_{a=1}^{D} F_a.$$

- The internal forces cancel in the total, so the lower wall on each axis carries the same $F_a$, and $\sum_a F_a = \tfrac12\sum_{\text{walls}} f_n^{c}$.
- With $\Omega = L^{D}$ the pressure is therefore the same from the contact sum and from the mean wall force,

$$P = \frac{1}{D\,\Omega}\left(\sum_{\text{pairs}} f_n^{c}\,\ell^{c} + \sum_{\text{walls}} f_n^{c}\,h^{c}\right) = \frac{1}{2D\,L^{D-1}}\sum_{\text{walls}} f_n^{c}.$$

- The equality holds only to the accuracy of the force balance, and a run on the default packing with walls agreed to $4\times10^{-10}$ relative ([Worked numbers](#compression-of-the-default-packing)).
- The pair sum alone is 6.4% too low there, because 50 of the 492 contacts are wall contacts.

**SoftPack note.**

### Pressure as the volume derivative of the energy

The virial pressure is the work needed to shrink the box. Dilate the whole system
affinely by a factor $\lambda$: every center-to-center vector becomes
$\lambda\boldsymbol\ell^{c}$ and the box size becomes $\lambda^{D}\Omega$, while the
diameters stay fixed. The overlap of contact $c$ is then
$\delta_c(\lambda) = s_c - \lambda\,\ell^{c}$, with $s_c = (d_i + d_j)/2$. With
$U_\text{tot} = \sum_c U(\delta_c)$,

$$\frac{dU_\text{tot}}{d\lambda}\bigg|_{\lambda=1} = \sum_c \frac{dU}{d\delta}\,\frac{d\delta_c}{d\lambda} = -\sum_c f_n^{c}\,\ell^{c}, \qquad \frac{d\Omega}{d\lambda}\bigg|_{\lambda=1} = D\,\Omega,$$

so

$$P = -\frac{dU_\text{tot}}{d\Omega} = \frac{1}{D\,\Omega}\sum_c f_n^{c}\,\ell^{c}.$$

This is the trace of $\sigma_{ab}$ over $D$. It holds for any configuration, balanced
or not. **SoftPack note**, checked numerically: for random overlapping bidisperse
configurations (2D and 3D, Hooke and Hertz) the contact sum and a finite-difference
$-dU_\text{tot}/d\Omega$ agree to 7 significant digits.

Two remarks:

- **Tangential forces drop out.** For disks and spheres the contact normal lies along $\boldsymbol\ell^{c}$, so a tangential (friction) force has $\mathbf f_t\cdot\boldsymbol\ell^{c} = 0$ and does not change $P$ (checked by adding random tangential forces).
  - It does enter the off-diagonal stress.
- **The kinetic term.** The trace of Agnolin's kinetic term over $D$ is $\sum_i m_i v_i^2/(D\Omega) = 2E_\text{kin}/(D\Omega)$, with $E_\text{kin}$ the total kinetic energy.
  - It vanishes in a static packing.

### Pressure and the mean contact force

Write the contact sum as a mean over contacts, $\sum_c f_n^c\ell^c = N_c\langle f\ell\rangle$,
and use $N_c = zN/2$ and $N/\Omega = \varphi/\langle v\rangle$, where
$\langle v\rangle$ is the mean particle area or volume:

$$P = \frac{z\,N\,\langle f\ell\rangle}{2D\,\Omega} = \frac{z\,\varphi\,\langle f\ell\rangle}{2D\,\langle v\rangle}.$$

With $\langle v\rangle = \pi\langle d^2\rangle/4$ in 2D and $\pi\langle d^3\rangle/6$ in
3D, both dimensions give the same form,

$$P = \frac{z\,\varphi\,\langle f\ell\rangle}{\pi\,\langle d^{D}\rangle}.$$

This is exact for the definitions above (checked on the same random configurations;
**SoftPack note**). For equal particles of diameter $d$, and neglecting the overlap in
$\ell \approx d$, it becomes

$$P = \frac{z\,\varphi\,\langle f\rangle}{\pi\,d^{D-1}}.$$

In 3D this is [Agnolin2007] Eq. (22), $P = z\Phi\langle N\rangle/(\pi a^2)$ ($\Phi$ the
packing fraction, $\langle N\rangle$ the mean normal force, $a$ the diameter), which
they derive "neglecting contact deflections before diameter a"; the 2D form is the
design doc's conversion. On compressed triangular (2D) and fcc (3D) lattices the
formula exceeds the exact virial pressure by exactly the factor $d/\ell = 1/(1 - \delta/d)$:
1.0001 at $\delta = 10^{-4}d$ (**SoftPack note**).

With Hookean contacts $\langle f\rangle = k\langle\delta\rangle$, which gives the
design doc's relation

$$\text{2D: } \frac{P}{k} = \frac{z\varphi}{\pi}\,\frac{\langle\delta\rangle}{d}, \qquad \text{3D: } \frac{P\,d}{k} = \frac{z\varphi}{\pi}\,\frac{\langle\delta\rangle}{d}.$$

Near jamming, $z\varphi/\pi = 4 \times 0.84/\pi = 1.07$ in 2D and
$6 \times 0.64/\pi = 1.22$ in 3D.

For the bidisperse default the exact form above is the right one. If the three pair
types touch in proportion to their numbers (small–small, small–large, large–large in
the ratio 1 : 2 : 1, so $\langle\ell\rangle \approx 1.2\,d$) and $f$ is uncorrelated
with $\ell$, then with $\langle d^2\rangle = 1.48\,d^2$,

$$\frac{P}{k} \approx \frac{z\varphi}{\pi}\,\frac{\langle\ell\rangle\,d}{\langle d^{2}\rangle}\,\frac{\langle\delta\rangle}{d} = 0.87\,\frac{\langle\delta\rangle}{d} \qquad (z = 4,\ \varphi = 0.84).$$

**SoftPack note**: an estimate (the pairing assumption is not checked on real
packings). It changes the prefactor from 1.07 to 0.87; the conclusion below, that the
dimensionless pressure is the typical overlap, holds either way.

### Dimensionless pressure and overlap

Dividing $P$ by its unit $k\,d^{\alpha-D}$ gives a pure number $\hat P$. From the
relation above with $f = k\delta^{\alpha-1}$,

$$\frac{\langle\delta^{\alpha-1}\rangle}{d^{\alpha-1}} \approx \frac{\pi}{z\varphi}\,\hat P, \qquad \hat P = \frac{P}{k\,d^{\alpha-D}}.$$

- Hooke: $\langle\delta\rangle/d \approx \hat P$ (prefactor $\pi/(z\varphi)$ of order 1).
  - At the default $\hat P = 10^{-4}$, overlaps are about $10^{-4}$ of a diameter.
- Hertz: $\langle\delta^{3/2}\rangle/d^{3/2} \approx \hat P$, so overlaps grow as
  $\hat P^{2/3}$: about $2\times10^{-3}$ of a diameter at $\hat P = 10^{-4}$.

**SoftPack note.** The jamming papers use the same unit: [OHern2003] "The pressure p,
stress Σ, bulk modulus B, and shear modulus G are measured in units of"
$\epsilon/\sigma^{d}$ (their $d$ is the dimension, their $\sigma$ the small diameter).
Since $\epsilon = k\,\sigma^{\alpha}$ (previous derivation),
$\epsilon/\sigma^{D} = k\,\sigma^{\alpha-D}$: $k$ in 2D and $k/d$ in 3D for Hookean
contacts, $k\,d^{1/2}$ and $k\,d^{-1/2}$ for Hertzian ones. The Leiden papers invert
the ratio: [Agnolin2007] "The elastic contact law introduces a dimensionless stiffness
parameter κ", $\kappa = (\tilde E/P)^{2/3}$ for Hertz contacts, and "κ sets the scale of
the typical normal deflection h in Hertzian contacts, as h/a ∼ 1/κ."

### Pressure and distance to jamming

At the jamming point $\varphi_c$ the particles just touch and $P = 0$. Compress an
isotropic packing affinely by a small strain $\varepsilon$: every center-to-center
distance shrinks by the factor $1-\varepsilon$, so (**SoftPack note**)

$$\varphi = \frac{\varphi_c}{(1-\varepsilon)^{D}} \approx \varphi_c\,(1 + D\varepsilon), \qquad \delta \approx \varepsilon\,\ell \approx \varepsilon\,d \quad\Rightarrow\quad \frac{\delta}{d} \approx \frac{\varphi - \varphi_c}{D\,\varphi_c},$$

and the pressure follows the force law,

$$P \propto f \propto \delta^{\alpha-1} \propto (\varphi - \varphi_c)^{\alpha-1}.$$

[OHern2003] measure this: "the pressure vanishes as a power law" as
$\varphi \to \varphi_c^{+}$, $p = p_0(\varphi - \varphi_c)^{\psi}$, with
$\psi = \alpha - 1$ "independent of polydispersity or dimensionality", and give the
affine argument: "If the deformation is affine, one would expect the exponent for the
pressure to be the same as for the force law". The real response is not affine, so
only the exponent survives; the prefactor $p_0$ is measured. Their Table I gives
$p_0 = 0.34$, $\psi = 1.01$ for 2D bidisperse harmonic packings, so $p = 10^{-4}$ is
$\varphi - \varphi_c \approx 3\times10^{-4}$ (**SoftPack note**; in their units, whose
larger pairs are softer than SoftPack's, so an order of magnitude only). For Hookean
contacts the three small numbers $\hat P$, $\langle\delta\rangle/d$ and
$\varphi - \varphi_c$ are therefore of the same order, as the design doc states.

### Isostatic contact numbers

A packing is isostatic when the number of unknown contact forces equals the number of
force-balance equations, so that the forces follow from the geometry alone.

- **Frictionless.** Each contact carries one unknown (its normal force), and each particle gives $D$ equations (central forces exert no torque).
  - Isostatic means $N_c = DN$, so $z_\text{iso} = 2D$: 4 in 2D, 6 in 3D.
  - [OHern2003] "For purely repulsive, frictionless systems of spherical particles, the number of force balance equations is Nd so the isostatic condition is" $Z = 2d$, and find that jammed packings reach it at $\varphi_c$ (their Table I: $Z_c = 3.98$ in 2D and 5.98 in 3D, $\pm0.02$).
- **Frictional, $\mu \to \infty$.** Each contact carries $D$ unknowns (normal plus $D-1$ tangential components), and each particle gives $D$ force and $D(D-1)/2$ torque equations.
  - Then $N_c D = N\left(D + D(D-1)/2\right)$, so $z_\text{iso} = D + 1$: 3 in 2D, 4 in 3D.
  - [Shundyak2007] "If in view of this inequality we treat these tangential forces as independent new degrees of freedom in the constraint counting, the isostatic value jumps from" $z^{0}\_\text{iso} = 2d$ to $z^{\mu}\_\text{iso} = d + 1$.
  - Their slowly prepared 2D packings extrapolate to $z = 3.98 \pm 0.02$ for $\mu \ll 1$ and $3.00 \pm 0.02$ for $\mu \gg 1$, "which are close to the frictionless and frictional isostatic bounds".
  - Finite $\mu$ gives values in between.
- **Finite periodic packings.** The $D$ uniform translations of the whole packing cost
  no energy and need no contact, so the frictionless count is $N_c = D(N-1)$ and
  $z = 2D(1 - 1/N)$: 3.984 for $N = 256$ in 2D (**SoftPack note**; $N$ counts the
  particles left after rattler removal).

## Defaults and their reasons

### Two dimensions

```julia
pack(               # run the packing
    dimension = 2   # 2D packing of disks
)                   # end of pack call
```

**Decision.** Two-dimensional packings (disks).

- `pack(...)` — [runs the packing](Interface-and-naming).
- `dimension = 2` — two-dimensional packing of disks ([dimension](#packdimension--)).
- **SoftPack choice.** 2D packings are the cheapest to make and to check by eye, and the bidisperse mixture below is the standard 2D one.
  - `dimension = 3` is an option ([Three dimensions](#three-dimensions)).
  - The dimension also fixes the particle shape, disks in 2D and spheres in 3D ([§4](Mass)).

### 256 particles

```julia
pack(                        # run the packing
    particles_number = 256   # 256 particles
)                            # end of pack call
```

**Decision.** 256 particles.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `particles_number = 256` — 256 particles ([particles_number](#packparticles_number--)).
- **SoftPack choice.** Small enough that `pack()` with no arguments finishes in
  seconds, and inside the range of jamming studies: [OHern2003] "We have studied the
  finite-size effects by varying the number of particles in the sample between
  4 < N < 4096 in 2D and 3D."
- At $\varphi = 0.84$ the default box is about 18.8 small diameters on a side ([Worked numbers](#worked-numbers)), so finite-size effects are large.
  - Production runs should set `particles_number`.

### Bidisperse mixture

```julia
pack(                                                                                                           # run the packing
    particles_size_distribution = Bidisperse(diameter_small = 1.0, ratio_diameter = 1.4, fraction_small = 0.5   # 50:50 mixture of diameters 1.0 and 1.4, closing the Bidisperse call
))                                                                                                              # end of the Bidisperse and pack calls
```

**Decision.** A 50:50 mixture (by number) of two diameters with ratio 1.4.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `particles_size_distribution = Bidisperse(diameter_small = 1.0, ratio_diameter = 1.4, fraction_small = 0.5)` — the default 50:50 mixture of diameters 1.0 and 1.4 ([particles_size_distribution](#packparticles_size_distribution--), [§3](Particle-size-distribution-and-length-unit)).
- [OHern2003] "In our two-dimensional (2D) simulations, we have used 50-50 mixtures of
  particles with a size ratio of 1.4 in order to prevent crystallization".
- The distribution's settings, its moments and the length-unit conventions are on
  [§3](Particle-size-distribution-and-length-unit).

### Hookean contacts

```julia
pack(                        # run the packing
    law_contact = Hookean(   # harmonic contact law
))                           # end of the Hookean and pack calls
```

**Decision.** Hookean (harmonic) contacts, $\alpha = 2$: $U = \tfrac12 k\delta^2$,
$f = k\delta$ ([Contact law](#contact-law)).

- `pack(...)` — [runs the packing](Interface-and-naming).
- `law_contact = Hookean(...)` — Hookean (harmonic) contacts with one stiffness for every pair ([law_contact](#packlaw_contact--)).
- The exponents are the jamming standard: [OHern2003] use the potential of their Eq. 1
  ([derivation](#oherns-potential-and-softpacks-single-stiffness)) and study both
  "α = 2 for repulsive harmonic springs" and "α = 5/2 for repulsive Hertzian
  interactions".
- One stiffness for every pair: **SoftPack choice**.
  - [OHern2003] divide the overlap by $\sigma_{ij}$, so their stiffness $\epsilon/\sigma_{ij}^{\alpha}$ is smaller for large pairs (table above); the two forms agree for a pair of small particles.
  - One $k$ makes `stiffness` a single spring constant that sets the force unit, the collision time ([§12](Time-step)) and the damping ([§8](Damping)), as in DEM codes: [LAMMPSgran] "Kn = elastic constant for normal particle repulsion (force/distance units or pressure units - see discussion below)".
  - The material Hertz law also grows with the pair's reduced radius; SoftPack's `Hertzian`, like O'Hern's, is the pure power law.
- Hookean is the default (**SoftPack choice**) because $k_n = k$ does not change with overlap.
  - The collision time $t_\text{col} = \pi\sqrt{M_n/k}$ ([§12](Time-step), $M_n$ the pair's normal effective mass, [§4](Mass)), the time step and the contact damping ratio are then fixed for the whole run: with equal masses $M_n = m/2$ and $t_\text{col} = \pi\sqrt{1/2}\,\tau = 2.22\,\tau$ at every contact.

### Stiffness 1 and the units

```julia
pack(                                       # run the packing
    law_contact = Hookean(stiffness = 1.0   # spring constant k = 1 sets the force unit
))                                          # end of the Hookean and pack calls
```

**Decision.** $k = 1$ sets the force unit. With the reference diameter $d_\text{ref} = 1$
(written $d$ below) as the length unit ([§3](Particle-size-distribution-and-length-unit)), the target pressure is the dimensionless pressure $\hat P$, which says how
deeply the particles overlap.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `law_contact = Hookean(stiffness = 1.0)` — spring constant $k = 1$, which sets the force unit ([law_contact](#packlaw_contact--)).
- **Why one number is enough.** The equilibrium of a static packing involves only the diameters, the contact law and the pressure: masses do not enter the force-balance equations.
  - With diameters measured in $d$, the only dimensionless combination of $d$, $k$ and $P$ is $\hat P = P/(k\,d^{\alpha-D})$ ([Dimensionless pressure and overlap](#dimensionless-pressure-and-overlap)).
  - Masses still change the path to equilibrium, and with it which packing an inertial algorithm reaches ([§4](Mass#mass-ratios-change-the-packing-reached)).
- **The pressure is the overlap.** [Agnolin2007]'s Eq. (22) and its 2D form ([derivation](#pressure-and-the-mean-contact-force)) give, for Hookean contacts, $\langle\delta\rangle/d = \hat P\,\pi/(z\varphi)$ with $\pi/(z\varphi)$ about 0.9 in 2D and 0.8 in 3D near jamming.
  - [Agnolin2007] "Under pressure P, the typical force in a contact is of order P a²".
- **The pressure is the distance to jamming.** For Hookean contacts
  $\hat P \sim \langle\delta\rangle/d \sim \varphi - \varphi_c$
  ([derivation](#pressure-and-distance-to-jamming); $\sim$ means equal up to a factor
  of order one).
- **The field reports pressure this way**: in units of the contact stiffness ([OHern2003], unit $\epsilon/\sigma^{d}$) or through the inverse ratio $\kappa$ ([Agnolin2007]).
  - Packings at the same $\hat P$ are the same packing in different units, so $k = 1$ loses nothing: **SoftPack choice** for the value.

### Target pressure

```julia
pack(                        # run the packing
    target = Pressure(1e-4   # compress until the contact pressure reaches 1e-4
))                           # end of the Pressure and pack calls
```

**Decision.** Compress to $P = 10^{-4}$ (in units of $k$ in 2D, $k/d$ in 3D, for the
default Hookean contacts). The pressure is the contact (virial) pressure from the
elastic contact forces only,

$$P = \frac{1}{D\,\Omega}\sum_{c} f_n^{c}\,\ell^{c}.$$

- `pack(...)` — [runs the packing](Interface-and-naming).
- `target = Pressure(1e-4)` — compress until the contact (virial) pressure is $10^{-4}$ ([target](#packtarget--)).
- It is the trace of the standard average-stress formula, [Agnolin2007] Eq. (8), divided by $D$; [Agnolin2007] "In the case of monodisperse sphere packings in equilibrium in uniform state of stress σ, pressure P = trσ/3 is directly related to the average normal force".
  - Derivation: [Pressure as the volume derivative of the energy](#pressure-as-the-volume-derivative-of-the-energy).
- Elastic contact forces only, no velocity term and no dashpot forces: the target is a static packing, where both vanish, and [Agnolin2007] stop when "the elastic contributions to the stress components equal the prescribed value P".
  - Leaving them out also keeps the controlled quantity free of the transient motion while the packing settles.
- $10^{-4}$: **SoftPack choice**, near jamming but high enough to converge quickly (overlaps of about $10^{-4}$ of a diameter).
  - Frictional jamming studies span pressures from $10^{-6}$ to $10^{-3}$ [Henkes2010] (Hertz–Mindlin particles, so their pressure unit differs from SoftPack's).
- The pressure must end within `tolerance_pressure` ($10^{-4}$ relative) of the
  target: $|P - 10^{-4}| \le 10^{-8}$ ([§5](Convergence-criterion)).

### Periodic boundaries

```julia
pack(                       # run the packing
    boundary = Periodic()   # periodic square (2D) or cube (3D) box
)                           # end of pack call
```

**Decision.** The box is a square (2D) or a cube (3D) with periodic boundaries.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `boundary = Periodic()` — periodic boundaries in every direction ([boundary](#packboundary--)).
- Periodic boundaries leave no surface layer: [Agnolin2007] "enclosed in a cubic or parallelipipedic cell with periodic boundary conditions".
- The square or cube is a **SoftPack choice**: [Agnolin2007] let the cell lengths $L_\alpha$ vary separately, and SoftPack scales every side by the same factor.
  - The compression is then isotropic by construction, with no change of aspect and no shear.
- The packing fraction at the target is higher than with walls, $0.840$ against $0.811$ for seed 1, because there is no wall layer ([Worked numbers](#compression-of-the-default-packing)).

### Dilute start

```julia
pack(                                 # run the packing
    initial_state = Dilute(           # random start in which no particles touch
        fraction_packing = 0.25       # starting packing fraction
))                                    # end of the Dilute and pack calls
```

**Decision.** Start from random, non-touching particles at packing fraction $\varphi_0 = 0.25$, all at rest, so that every force and the pressure are zero at the start.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `initial_state = Dilute(...)` — random particles at rest, none touching ([initial_state](#packinitial_state--)).
- `fraction_packing = 0.25` — the starting packing fraction $\varphi_0$.
- A loose start is the usual one: [Agnolin2007] "Numerical samples are most often produced by compression of an initially loose configuration (a granular gas) in which the grains do not touch."
- The box side is $L_0 = \left(\sum_i v(d_i)/\varphi_0\right)^{1/D}$, with $v(d)$ from [Packing fraction](#packing-fraction).
- The positions come from random sequential addition, placing particles in order of decreasing diameter, equal diameters in index order.
  - A trial position is drawn uniformly and kept only if the gap $r_{ij} - (d_i + d_j)/2$ to every placed particle is positive; otherwise it is drawn again.
  - A trial draws one number $u_a \in [0, 1)$ per axis, in the order $x$, $y$, $z$, with `rand(random_number_generator)`.
  - The center is at $u_a L_0$ along axis $a$ with `Periodic()`, and at $d_i/2 + u_a\,(L_0 - d_i)$ with `Walls()`.
  - After $10^4$ failed trials for one particle, `pack()` throws an `ArgumentError` that asks for a lower `fraction_packing`.
- The draws of a run, in order, are the diameters ([§3](Particle-size-distribution-and-length-unit)) and then these trials ([§10](Reproducibility)), and nothing after them is random.
- Largest first is a **SoftPack choice**, so the particles that need the most room are placed while there is room.
- All at rest is a **SoftPack choice**, because nothing moves until the first compression step makes a force.
- $\varphi_0 = 0.25$ is a **SoftPack choice**, low enough that every start is quick and non-touching.
  - In a Python test (256 particles, 50:50 mixture of 1.0 and 1.4, seeds 1 to 5, NumPy's generator) no particle needed more than 14 trials in 2D, with periodic boundaries or walls, and the average was about 2 per particle.
  - In 3D, no particle needed more than 169 trials at 0.25.
  - Placement still finished up to $\varphi_0 = 0.55$ in 2D and 0.30 in 3D under the $10^4$ cap.
  - The smallest gap at the start was $1.8\times10^{-3}$ (periodic, `StableRNG(1)`), so the start has no overlap, and a gap that small is not a contact.

### Isotropic compression

```julia
pack(                                   # run the packing
    protocol = IsotropicCompression(    # shrink the box in isotropic steps
        strain_step = 1e-2              # the box side shrinks by 1% in the first step
))                                      # end of the IsotropicCompression and pack calls
```

**Decision.** Shrink the box and every position by the same factor in steps, minimize after every step, and stop when the pressure is within `tolerance_pressure` of the target.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `protocol = IsotropicCompression(...)` — isotropic steps ([protocol](#packprotocol--)).
- `strain_step = 1e-2` — the first step's relative shrink $\epsilon$ of the box side.
- Start with the accepted state equal to the initial state, and repeat the following.
  1. **Trial.** Set $L = (1 - \epsilon)\,L_a$ and $\mathbf r_i = (1 - \epsilon)\,\mathbf r_{a,i}$, with every velocity zero and the walls moving with the box.
  2. **Minimize** at this $L$ with `algorithm`, from rest with its counters reset, until `convergence_criteria` holds ([§5](Convergence-criterion)).
  3. **Read $P$** ([Stress and pressure](#stress-and-pressure)).
     - Within the band, the trial is the returned packing.
     - Below the band, the trial becomes the accepted state.
     - Above the band, the trial is rejected, $\epsilon \to \epsilon/2$, and the step starts again from the same accepted state.
- The rule is a **SoftPack choice** that needs only the target and `tolerance_pressure`, gives the same steps for the same inputs, and approaches the target from below.
  - $\epsilon$ is never enlarged again.
- Every minimization counts toward `steps_number_max`, and a run that reaches it, or whose $\epsilon$ falls below $10^{-14}$, is returned with `converged = false` ([§6](A-packing-that-does-not-converge)).
- With no contact, $\langle f_n\rangle = 0$, so the `RelativeForce` test ([§5](Convergence-criterion)) could never hold, and with a few contacts it asks for forces below round-off.
  - So the scale $\langle f_n\rangle$ has a floor $f_\text{floor} = P_\text{target}\,d^{D-1}/10$, and the torque scale has the same floor times $\langle d\rangle$.
  - Without the floor the probe's minimization used its whole $2\times10^{6}$-step cap at the first contacts, with $P$ below $2\times10^{-17}$ and 5 to 12 contacts.
  - At the target the floor does not act: $\langle f_n\rangle \approx 1.1\times10^{-4}$ against $f_\text{floor} = 10^{-5}$.
- The other `convergence_criteria` options end the minimization as [§5](Convergence-criterion) says, each deciding rest at the trial box, and the band decides the rest.
  - `RestartTest` runs its watch once, on the trial that lies in the band, before it is returned.
- $\epsilon = 10^{-2}$ is a **SoftPack choice**, because the cost has no clear trend in $\epsilon$ and 1% steps keep each minimization close to the last.
  - Periodic, seed 1: 222 compression steps and 72 561 FIRE steps at $\epsilon = 0.003$, 88 and 67 242 at 0.01, 47 and 105 379 at 0.03, and 37 and 48 735 at 0.1.
  - The end packing changes with $\epsilon$ (packing fraction 0.8358 to 0.8417, no trend), so `strain_step` is recorded in every output ([§11](Outputs)).
- `StokesDrag(active_during = :compression)` ([§8](Damping)) is on in every minimization of this protocol, for velocity and spin together, and goes off when the pressure first lies within the band.
  - The run then minimizes once more with drag off until `convergence_criteria` holds, and `RestartTest` ([§5](Convergence-criterion)) then runs its watch.
  - If the pressure has left the band by then, the packing is returned with `converged = false`.
- A restart needs the accepted state, $\epsilon$, the counts of accepted and rejected steps, and whether drag is on ([§6](A-packing-that-does-not-converge)).

### FIRE

```julia
pack(                   # run the packing
    algorithm = FIRE(   # minimize with FIRE
))                      # end of the FIRE and pack calls
```

**Decision.** Minimize with FIRE.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE()` — minimize with FIRE ([algorithm](#packalgorithm--)).
- FIRE was introduced in [Bitzek2006] and assessed and implemented in LAMMPS in [Guenole2020].
  - Its settings are on [§14](FIRE-settings).
  - `DampedDynamics()` is the other algorithm ([§7](Algorithms-and-combinations), [§8](Damping)).

### Frictionless contacts

```julia
pack(                          # run the packing
    friction_model = nothing   # frictionless contacts
)                              # end of pack call
```

**Decision.** Frictionless contacts.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `friction_model = nothing` — frictionless contacts ([friction_model](#packfriction_model--)).
- **SoftPack choice.** FIRE on a frictionless packing has a well-defined end state (a stationary point of the energy, a minimum unless it is a saddle that [`RestartTest`](Convergence-criterion#restarttest) can detect) and known checks: the jamming packing fraction and $z \to 4$ in 2D ([Isostatic contact numbers](#isostatic-contact-numbers)).
  - Frictional packings depend on the preparation path ([§7](Algorithms-and-combinations)).
  - Friction models are on [§13](Friction-models).

## Options

### Three dimensions

```julia
pack(               # run the packing
    dimension = 3   # 3D packing of spheres
)                   # end of pack call
```

Spheres instead of disks. What changes:

- `pack(...)` — [runs the packing](Interface-and-naming).
- `dimension = 3` — three-dimensional packing of spheres ([dimension](#packdimension--)).
- The pressure unit is $k/d$ (Hookean) and $P\,d/k = (z\varphi/\pi)\langle\delta\rangle/d$, with $z\varphi/\pi \approx 1.2$ near jamming ($z \approx 6$, $\varphi \approx 0.64$).
  - [OHern2003] find $\varphi^{\ast} = 0.639 \pm 0.001$ (their Eq. 5) for 3D monodisperse packings in the limit of large $N$.
- The frictionless isostatic contact number is 6.
- `Density` masses use the sphere volume, and the moment of inertia is a sphere's, $I = \tfrac25 mR^2$ ([§4](Mass)).
- [OHern2003] study 3D bidisperse and monodisperse packings
  ([§3](Particle-size-distribution-and-length-unit)).

### Hertzian contacts

```julia
pack(                                        # run the packing
    law_contact = Hertzian(stiffness = 1.0   # Hertzian contact law, alpha = 5/2
))                                           # end of the Hertzian and pack calls
```

$\alpha = 5/2$: $U = \tfrac25 k\delta^{5/2}$, $f = k\delta^{3/2}$,
$k_n = \tfrac32 k\delta^{1/2}$.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `law_contact = Hertzian(stiffness = 1.0)` — Hertzian contact law, $\alpha = 5/2$ ([law_contact](#packlaw_contact--)).
- Used by [OHern2003] ("α = 5/2 for repulsive Hertzian interactions") and, with a tangential Mindlin force, by the Leiden frictional papers ([Henkes2010]; [§13](Friction-models)).
  - `Mindlin` friction needs `Hertzian` contacts.
- $k$ now has units of $\text{force}/\text{length}^{3/2}$ and the pressure unit is $k\,d^{\alpha-D}$: $k\,d^{1/2}$ in 2D, $k\,d^{-1/2}$ in 3D.
  - With $d = 1$ the numbers are the same, but $P = 10^{-4}$ now means overlaps of about $\hat P^{2/3} \approx 2\times10^{-3}$ of a diameter ([Worked numbers](#worked-numbers)).
- The contact stiffness grows with overlap, so the collision time shrinks as the packing is compressed.
  - The time step uses the stiffness at the largest overlap expected and checks it during the run ([§12](Time-step)); contact damping is set as a ratio so it keeps its meaning ([§8](Damping)).
- Like the Hookean law, it is the pure power law with one $k$ for every pair (no
  reduced-radius factor).

### Walls

```julia
pack(                              # run the packing
    boundary = Walls(              # rigid flat walls instead of periodic boundaries
        has_friction = true,       # wall contacts use the particle friction model (default of Walls)
    ),                             # end of Walls call
)                                  # end of pack call
```

A non-periodic box: a flat, rigid wall on each of the $2D$ sides.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `boundary = Walls(...)` — walls instead of periodic boundaries ([boundary](#packboundary--)).
- Each wall contact uses the `law_contact` law and stiffness of the particle contacts, with the wall a flat surface of infinite mass.
  - **SoftPack choice**; a separate wall law may be added later.
  - The effective mass of a wall contact is $m_i$, where a pair has the reduced mass $m_i m_j/(m_i + m_j)$.
- `has_friction = true` — with `friction_model` set ([§13](Friction-models)), a wall contact has the same friction model and coefficients as a particle contact, and its own tangential spring.
  - **SoftPack choice**; `Walls(has_friction = false)` makes wall contacts carry the normal force only.
  - With `friction_model = nothing` the walls are frictionless either way.
- Start positions are drawn so that each particle lies inside the walls, and the compression moves the walls with the box ([Dilute start](#dilute-start), [Isotropic compression](#isotropic-compression)).
- The pressure counts a wall contact like a pair contact, with $\ell^{c} = h$ the distance from the center to the wall ([Pressure with walls](#pressure-with-walls)).

### Other particle counts, algorithm and friction

- `particles_number`: any number ≥ 2.
- `algorithm = DampedDynamics()`: damped molecular dynamics
  ([§7](Algorithms-and-combinations), [§8](Damping)).
- `friction_model = CundallStrack(...)` or `Mindlin(...)` ([§13](Friction-models)).
  - With friction the jammed contact number lies between $D + 1$ and $2D$ ([Isostatic contact numbers](#isostatic-contact-numbers)).

## Worked numbers

All numbers below were computed (Python checks) for the default 2D mixture
($d = 1$, $k = 1$, $m = 1$, $N = 256$, $P = 10^{-4}$). Values marked *estimate* use
$\varphi \approx 0.84$, $z \approx 4$ and random pairing ($\langle\ell\rangle = 1.2$).
**SoftPack note.**

| Quantity | Value |
|---|---|
| mean particle area $\pi\langle d^2\rangle/4$ | 1.1624 |
| box area at $\varphi = 0.84$ | 354.25 (side 18.82) |
| box volume for $N = 256$ in 3D at $\varphi = 0.64$ | 392.07 (side 7.32) |
| $N_c = zN/2$ at $z = 4$ (before rattler removal) | 512 |
| $\sum_c f_n^c\ell^c = D\,\Omega\,P$ | 0.0709 (2 $\times$ 354.25 $\times\,10^{-4}$) |
| mean contact force $\langle f\rangle$ (estimate) | $1.15\times10^{-4}$ |
| mean overlap $\langle\delta\rangle$, Hookean (estimate) | $1.15\times10^{-4}$ |
| same from the monodisperse formula, $\pi P/(z\varphi)$ | $0.94\times10^{-4}$ |
| $z\varphi/\pi$ near jamming, 2D / 3D | 1.07 / 1.22 |
| $\varphi - \varphi_c$ at $p = 10^{-4}$ from [OHern2003] Table I (2D bidisperse, harmonic) | $3.2\times10^{-4}$ |
| affine estimate $\delta/d \approx (\varphi - \varphi_c)/(D\varphi_c)$ from that, at $\varphi_c = 0.84$ | $1.9\times10^{-4}$ |
| Hertzian: typical overlap $\langle f\rangle^{2/3}$ (estimate) | $2.4\times10^{-3}$ |
| Hertzian: contact stiffness $\tfrac32 k\delta^{1/2}$ at that overlap | 0.073 |
| Hookean collision time, equal masses, $\pi\sqrt{M_n/k}$ | $2.22\,\tau$ |
| Hertzian collision time at the typical overlap, equal masses | $8.2\,\tau$ |
| isostatic $z$, frictionless / $\mu\to\infty$, 2D | 4 / 3 |
| isostatic $z$ for $N = 256$ with periodic boundaries, frictionless 2D | 3.984 |

The affine estimate of the overlap ($1.9\times10^{-4}$) and the force-balance estimate
($1.15\times10^{-4}$) differ by less than a factor 2: the response near jamming is not
affine, and O'Hern's larger pairs are softer than SoftPack's.

### Compression of the default packing

The initial state is from `StableRNG(1)` in Julia (diameters 128 of 1.0 and 128 of 1.4, indices 1 to 128 the small ones, then the trials of [Dilute start](#dilute-start)). The compression is a Python probe with FIRE 2.0 and the force floor, not SoftPack code (**SoftPack note**).

| Quantity | `Periodic()` | `Walls()` |
|---|---|---|
| total particle area | 297.57 | 297.57 |
| box side $L_0$ at $\varphi_0 = 0.25$ | 34.50 | 34.50 |
| trial positions drawn for 256 particles | 493 | 514 |
| most trials for one particle | 19 | 24 |
| smallest gap at the start | $1.8\times10^{-3}$ | $7.5\times10^{-4}$ |
| first compression step with a contact | 45 ($\varphi = 0.618$) | 48 ($\varphi = 0.656$) |
| compression steps to the band (accepted + rejected) | 88 (70 + 18) | 82 (64 + 18) |
| FIRE steps in all | 67 242 | 62 411 |
| final box side $L$ | 18.825 | 19.158 |
| final packing fraction $\varphi$ | 0.8397 | 0.8108 |
| final pressure $P$ | $1.0001\times10^{-4}$ | $0.99994\times10^{-4}$ |
| pair + wall contacts | 501 + 0 | 442 + 50 |
| mean contact force $\langle f_n\rangle$ | $1.149\times10^{-4}$ | $1.286\times10^{-4}$ |
| largest net force on a particle | $1.1\times10^{-12}$ | $1.3\times10^{-12}$ |
| pressure from the pair sum alone | $1.0001\times10^{-4}$ | $0.9362\times10^{-4}$ |
| pressure from the mean wall force | – | $0.99994\times10^{-4}$ |

The largest net force is below $\epsilon_F\langle f_n\rangle$ in both columns ($1.15\times10^{-12}$ and $1.29\times10^{-12}$), and $\lvert P - 10^{-4}\rvert/10^{-4}$ is $9.7\times10^{-5}$ and $6.0\times10^{-5}$, inside the band of $10^{-4}$. The contact number before any rattler is removed is $z = 2\cdot 501/256 = 3.91$ for periodic boundaries.

## Open questions

- **Walls and the rattler rules.** Whether a wall contact counts toward the contact number in [§9](Rattler-rules) is not designed.
- **Not probed.** The compression was run only for frictionless 2D packings with FIRE and the default `convergence_criteria`; friction, drag, 3D, `DampedDynamics` and the other `convergence_criteria` options follow the same rules but have not been run.
- The values $z\varphi/\pi \approx 1.1$ and 1.2 near jamming are the design doc's conversions from monodisperse formulas; for the bidisperse default the prefactor is about 0.87 under the random-pairing estimate above.
  - Measuring $P/\langle\delta\rangle$ on real SoftPack packings would settle it.
- `target` has no alternative listed in the design doc (§0 leaves the *Other choices*
  column empty).

## Related pages

- [§0 Every default at a glance](Every-default-at-a-glance)
- [§3 Particle size distribution and length unit](Particle-size-distribution-and-length-unit)
- [§4 Mass](Mass): the mass unit, effective masses
- [§5 Convergence criterion](Convergence-criterion): when the pressure counts as reached
- [§7 Algorithms and combinations](Algorithms-and-combinations)
- [§8 Damping](Damping)
- [§9 Rattler rules](Rattler-rules): which particles count in $z$
- [§12 Time step](Time-step): the collision time
- [§13 Friction models](Friction-models)
- [§14 FIRE settings](FIRE-settings)
- [Notation](Notation), [References](References)

## References

- **[Agnolin2007]** Ivana Agnolin, Jean-Noël Roux (2007). *Internal states of model isotropic granular packings. I. Assembling process, geometry, and contact networks*. Physical Review E **76**, 061302. [doi:10.1103/physreve.76.061302](https://doi.org/10.1103/physreve.76.061302).
- **[Bitzek2006]** Erik Bitzek, Pekka Koskinen, Franz Gähler, Michael Moseler, Peter Gumbsch (2006). *Structural Relaxation Made Simple*. Physical Review Letters **97**, 170201. [doi:10.1103/physrevlett.97.170201](https://doi.org/10.1103/physrevlett.97.170201).
- **[Guenole2020]** Julien Guénolé, Wolfram G. Nöhring, Aviral Vaid, Frédéric Houllé, Zhuocheng Xie, Aruna Prakash, Erik Bitzek (2020). *Assessment and optimization of the fast inertial relaxation engine (fire) for energy minimization in atomistic simulations and its implementation in lammps*. Computational Materials Science **175**, 109584. [doi:10.1016/j.commatsci.2020.109584](https://doi.org/10.1016/j.commatsci.2020.109584).
- **[Henkes2010]** S. Henkes, M. van Hecke, W. van Saarloos (2010). *Critical jamming of frictional grains in the generalized isostaticity picture*. EPL (Europhysics Letters) **90**, 14003. [doi:10.1209/0295-5075/90/14003](https://doi.org/10.1209/0295-5075/90/14003).
- **[LAMMPSgran]** LAMMPS developers. *LAMMPS documentation: pair_style gran/hooke, gran/hooke/history, gran/hertz/history*. <https://docs.lammps.org/pair_gran.html>. Accessed 2026-11-18.
- **[OHern2003]** Corey S. O’Hern, Leonardo E. Silbert, Andrea J. Liu, Sidney R. Nagel (2003). *Jamming at zero temperature and zero applied stress: The epitome of disorder*. Physical Review E **68**, 011306. [doi:10.1103/physreve.68.011306](https://doi.org/10.1103/physreve.68.011306).
- **[Shundyak2007]** Kostya Shundyak, Martin van Hecke, Wim van Saarloos (2007). *Force mobilization and generalized isostaticity in jammed packings of frictional grains*. Physical Review E **75**, 010301. [doi:10.1103/physreve.75.010301](https://doi.org/10.1103/physreve.75.010301).
