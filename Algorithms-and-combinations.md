# 7. Algorithms and combinations

Design decision source: [DECISIONS.md §7](https://github.com/ColtonKawamura/SoftPack/blob/main/DECISIONS.md#7-algorithms-and-combinations).
Status: pre-release (`0.1.0-DEV`); the engine in `src/` implements the settings on this page.

## Summary

`pack()` has two algorithms that bring a packing to rest: `FIRE()`, the default, and
`DampedDynamics()`. FIRE is a minimizer that moves the particles with modified
dynamics; damped dynamics is Newton's equations with dashpots. Any algorithm can be
combined with any contact law, friction model, target, convergence test and rattler
rule. To make that possible, force models (the normal law plus friction, holding the
contact history) and algorithms exchange positions and rotations one way and forces
and torques the other, and the force model also hands out a table with a row per
contact ([below](#interface-between-force-models-and-algorithms)); velocities never
go into the force model. FIRE with friction is allowed but labeled non-standard:
frictional forces depend on the path the contacts slid along, FIRE's path is not a
physical one, and published frictional packings are made with damped dynamics. Because
frictional packings depend on how they were made, the algorithm and its damping settings
are recorded in every output as part of the packing's identity. `DampedDynamics` also takes an
`integrator`: the centered velocity Verlet by default, with the lagged velocity Verlet and
the semi-implicit Euler as options ([below](#dampeddynamicsintegrator--)).

## Settings

---

### `algorithm = FIRE()`

```julia
pack(                    # run the packing
    algorithm = FIRE()   # minimize with FIRE (default)
)                        # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE()` **(default)** — [Fast Inertial Relaxation Engine](FIRE-settings); steers velocities toward the net force and zeroes them when motion turns uphill.
  - FIRE's own parameters are in [§14](FIRE-settings).
  - The `damping_model` and `drag_model` settings are in [§8](Damping).
  - **SoftPack choice**: the default packing is frictionless ([§2](Default-packing)), where FIRE has a well-defined end state (a stationary point of $U$, a minimum unless it is a saddle) and is fast — 1,332 steps on the frictionless probe against `DampedDynamics`'s 22,761 ([Worked numbers](#worked-numbers)).

---

### `algorithm = DampedDynamics(...)`

```julia
pack(                              # run the packing
    algorithm = DampedDynamics()   # Newton's equations with contact dashpots
)                                  # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = DampedDynamics(...)` — Newton's equations with contact dashpots ([equation of motion](#damped-dynamics-equation-of-motion)):

$$\mathbf{M}\ddot{\mathbf{q}} = \mathbf{F} - \boldsymbol\Gamma\dot{\mathbf{q}}$$

Use for frictional packings (the literature's method: [Xiong2019], [Santos2024], [Somfai2007], [Agnolin2007]) and whenever the packing should come from physical damped motion. `damping_model` and `drag_model` settings are in [§8](Damping); the time step is in [§12](Time-step). Slower than FIRE: 22,761 steps frictionless on the probe against FIRE's 1,332 ([Worked numbers](#worked-numbers)).

---

### `DampedDynamics(integrator = …)`

```julia
pack(                                             # run the packing
    algorithm = DampedDynamics(                   # damped dynamics instead of the default FIRE
        integrator = :centered_velocity_verlet,   # dashpot on the end-of-step velocity (default)
    )                                             # end of DampedDynamics call
)                                                 # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = DampedDynamics(...)` — [damped dynamics](#damped-dynamics-equation-of-motion), Newton's equations with contact dashpots.
- `integrator = :centered_velocity_verlet` **(default)** — the dashpot force uses the end-of-step velocity, so the velocity update is implicit ([page](Centered-velocity-Verlet)).
  - **SoftPack choice**: of the three it is the most accurate, and its stable step does not shrink with damping ([reasons](#the-integrator-centered-velocity-verlet)).
- `integrator = :lagged_velocity_verlet` — the dashpot force uses the half-step velocity, which is explicit and cheap ([page](Lagged-velocity-Verlet)).
- `integrator = :semi_implicit_euler` — the dashpot force uses the velocity at the start of the step ([page](Semi-implicit-Euler-for-DampedDynamics)).
  - FIRE's own `integrator` is a separate setting ([§14](FIRE-settings)).

The three differ only in which velocity $\mathbf v^{\ast}$ the dashpot uses when the new acceleration is computed:

$$
\mathbf a_{n+1} =
\frac{
\mathbf F(\mathbf r_{n+1}) -
\underbrace{
\gamma\,\mathbf v^{\ast}
}_\text{dashpot velocity}
}{m}
$$

---

## Model

### Symbols

| Symbol | Meaning |
|---|---|
| $\mathbf q$ | all coordinates stacked: positions $\mathbf x_i$, and rotation angles $\theta_i$ when friction is on (2D) |
| $\mathbf M$ | diagonal mass matrix: $m_i$ on each position coordinate, $I_i$ on each rotation |
| $m_i$, $I_i$, $R_i$ | mass, moment of inertia ($I = \kappa mR^2$, $\kappa = 1/2$ for a disk in 2D, [§4](Mass)) and radius of particle $i$ |
| $\mathbf v_i$, $\omega_i = \dot\theta_i$ | velocity and spin |
| $\mathbf F$, $\mathbf F_i$, $T_i$ | stacked generalized forces; force and torque on particle $i$ |
| $U$ | elastic energy of the normal contacts ([§2](Default-packing)) |
| $\hat{\mathbf n}$, $\hat{\mathbf t}$ | contact normal (from $i$ to $j$) and 2D tangent $\hat{\mathbf z}\times\hat{\mathbf n}$ |
| $\delta$, $v_n$, $v_t$ | overlap, separation speed and slip speed of a contact ([§8](Damping)) |
| $F_n^\text{el}$, $F_t^\text{el}$ | elastic normal and tangential contact forces |
| $k_n$, $k_t$ | normal and tangential contact stiffness |
| $\xi$ | tangential spring stretch (contact history) |
| $\mu$ | friction coefficient |
| $\gamma_n$, $\gamma_t$ | dashpot coefficients (force per velocity) |
| $\boldsymbol\Gamma$, $\mathbf K_0$ | damping matrix and unstressed stiffness matrix |
| $a$, $a_v$, $a_s$, $b$ | Rayleigh constants: drag rate (velocity, spin) and stiffness-proportional constant |
| $\zeta$, $\omega_c$, $M_n$, $M_t$ | damping ratio, contact frequency $\sqrt{k_n/M_n}$, normal and tangential effective masses |
| $\omega_\ell$, $\beta_\ell$ | frequency and decay rate of mode $\ell$ |
| $\Delta t$, $\alpha$, $P$ | time step, FIRE's mixing coefficient, power (on this page $P$ is the power, not the pressure) |

### The two algorithms

| | `FIRE()` (default) | `DampedDynamics()` |
|---|---|---|
| Equation | Newton's equations plus a term that steers the velocity toward the force, with velocity resets ([Bitzek2006], [§14](FIRE-settings)) | $\mathbf M\ddot{\mathbf q} = \mathbf F - \boldsymbol\Gamma\dot{\mathbf q}$ ([below](#damped-dynamics-equation-of-motion)) |
| Removes energy by | mixing $\mathbf v$ toward $\mathbf F$; zeroing $\mathbf v$ when the power $P = \mathbf F\cdot\mathbf v \le 0$ | contact dashpots, optional Stokes drag, Coulomb sliding |
| Default `damping_model`, `drag_model` | `nothing`, `nothing` | `ContactDamping(0.98, 0.98)`, `nothing` |
| Time step | starts at $t_\text{col}/50$, adapts between 0.02 and 10 times that | fixed, $t_\text{col}/50$ ([§12](Time-step)) |
| Integrator | semi-implicit Euler (default) or velocity Verlet | centered velocity Verlet (default), lagged velocity Verlet or semi-implicit Euler ([`integrator`](#dampeddynamicsintegrator--)) |
| Is the path a physical trajectory? | no | yes, of a damped mechanical system |
| Frictionless end state | a stationary point of $U$, a minimum unless it is a saddle | a stationary point of $U$, a minimum unless it is a saddle |
| Frictional end state | a static state reached along FIRE's path: **non-standard** | a static state reached by damped motion: the literature's method |
| Used for frictional packings by | none found (design doc, searched 2026-11-18) | [Xiong2019], [Santos2024], [Somfai2007], [Agnolin2007] |

### Damped dynamics: equation of motion

For particle $i$, with the sums over its contacts $c$,

$$m_i\,\ddot{\mathbf x}_i = \sum_{c \ni i}\mathbf f_{c\to i} - a_v\,m_i\,\dot{\mathbf x}_i, \qquad I_i\,\ddot\theta_i = \sum_{c \ni i}T_{c\to i} - a_s\,I_i\,\dot\theta_i .$$

For a contact between $i$ and $j$ the force on $j$ is $F_n\hat{\mathbf n} + F_t\hat{\mathbf t}$
and the force on $i$ is its opposite ([§8](Damping)):

$$F_n = \max\left(0,\ F_n^\text{el} - \gamma_n v_n\right), \qquad F_t = \begin{cases} F_t^\text{el} - \gamma_t v_t & \text{stuck},\\ F_t^\text{el} & \text{sliding},\end{cases}$$

with $F_n^\text{el} = k\,\delta^{\alpha-1}$ ($\alpha = 2$ Hooke, $5/2$ Hertz) and
$F_t^\text{el} = -k_t\xi$. The tangential force acts at the contact point, so it applies
the torques $T_{c\to j} = -R_j F_t$ and $T_{c\to i} = -R_i F_t$ (about $\hat{\mathbf z}$). In
3D, $I_i\dot{\boldsymbol\omega}\_i = \sum_c \mathbf T_{c\to i} - a_s I_i\boldsymbol\omega_i$ for
spheres (isotropic inertia), with torques $\mathbf b\times\mathbf f_t$ ($\mathbf b$ the lever
arm to the contact point).

Collected into one vector, and linearized about a packing (dashpots switched on, no
sliding, no clipping):

$$\mathbf M\ddot{\mathbf q} = \mathbf F(\mathbf q) - \boldsymbol\Gamma\,\dot{\mathbf q}, \qquad \boldsymbol\Gamma = a\,\mathbf M + b\,\mathbf K_0 .$$

The rotational rows of $\mathbf M$ hold $I_i$; the rotational rows of $\boldsymbol\Gamma$
hold the tangential dashpots through the lever arms $R_i$, and $a_s I_i$ for spin drag
(`StokesDrag(rate_drag_spin = ...)`, with $a = a_v = a_s$ for the proportional form). With the
defaults:

- `drag_model = nothing`, so $a = 0$;
- `ContactDamping(ratio_damping_normal = 0.98, ratio_damping_tangential = 0.98)` with Hookean contacts and equal masses: each contact has $b = \gamma_n/k_n = \gamma_t/k_t = 2\zeta/\omega_c$, and the same $b$ in both directions with matched friction ([§8](Damping), [§13](Friction-models)).
  - For $m = k = 1$: $M_n = 1/2$, $\omega_c = \sqrt2/\tau$, $\gamma_n = 0.98\times2\sqrt{k M_n} = 1.386$, and with friction $k_t = 1/3$, $M_t = 1/6$, $\gamma_t = 0.98\times2\sqrt{k_t M_t} = 0.462$, so $b = b_t = 1.386\,\tau$.

Every underdamped mode then decays at $\beta_\ell = (a + b\,\omega_\ell^2)/2$
([§8](Damping)).

### FIRE in brief

FIRE 2.0 ([Guenole2020], with SoftPack's settings in [§14](FIRE-settings)) takes
an integrator step and adjusts it with the power $P = \mathbf F\cdot\mathbf v$:

- $P > 0$ (downhill): mix $\mathbf v \leftarrow (1-\alpha)\,\mathbf v + \alpha\,\lvert\mathbf v\rvert\,\hat{\mathbf F}$;
  after 20 such steps in a row, grow $\Delta t$ by 1.1 (up to 10 times the start) and
  shrink $\alpha$ by 0.99.
- $P \le 0$ (uphill): move back half a step, $\mathbf x \leftarrow \mathbf x - \tfrac12\Delta t\,\mathbf v$,
  set $\mathbf v = 0$, halve $\Delta t$ (not below 0.02 times the start), reset $\alpha = 0.25$.

[Guenole2020] "Since the velocities are reset to zero at the beginning of the pseudo-dynamic
run and also periodically during the run in FIRE 2.0, it turns out that both integrators
are almost identical". How the power, the norm
$\lvert\mathbf v\rvert$ and the mixing treat spins, which have different units from
velocities, is not designed ([Open questions](#open-questions)).

### The tangential spring and the Coulomb limit

Both friction models keep, for each open contact, the tangential spring stretch $\xi$,
the integral of the slip speed over the life of the contact ([§13](Friction-models)).
In 2D, with the slip speed
$v_t = \hat{\mathbf t}\cdot(\mathbf v_j - \mathbf v_i) - R_j\omega_j - R_i\omega_i$,
the Cundall–Strack update over one step is

$$\xi^\text{trial} = \xi + v_t\,\Delta t, \qquad \xi \leftarrow \begin{cases}\xi^\text{trial} & k_t\,\lvert\xi^\text{trial}\rvert \le \mu\,F_n^\text{el} \quad \text{(stuck)},\\ \operatorname{sign}(\xi^\text{trial})\,\mu F_n^\text{el}/k_t & \text{otherwise (sliding)},\end{cases}$$

with $\xi = 0$ when the contact forms and when the particles stop overlapping. The elastic tangential force is
$F_t^\text{el} = -k_t\xi$, so the cap is the Coulomb limit
$\lvert F_t^\text{el}\rvert \le \mu F_n^\text{el}$ (`limit_coulomb = :elastic`,
[§8](Damping)). In terms of positions alone, $v_t\Delta t$ is the relative
tangential displacement of the two contact points over the step,
$\Delta\xi = \hat{\mathbf t}\cdot(\Delta\mathbf x_j - \Delta\mathbf x_i) - R_j\Delta\theta_j - R_i\Delta\theta_i$.
The sources:

- [Silbert2001] "Static friction is implemented by keeping track of the elastic shear displacement throughout the lifetime of a contact."
  - The displacement is "set to zero at the initiation of a contact", and the friction limit "is modeled by truncating the magnitude of u_tij as necessary to satisfy |F_tij| < |µF_nij|."
- [Xiong2019], for the same Cundall–Strack model in 2D: the displacement "is set to zero
  when the pair of disks i and j is no longer in contact".

The contact history follows these rules (decided in the design doc's [§7](https://github.com/ColtonKawamura/SoftPack/blob/main/DECISIONS.md#the-contact-table-and-the-contact-history)):

- Reset: $\xi$ is created at 0 when the contact forms ($\delta > 0$) and set to 0 when the two particles stop overlapping ($\delta \le 0$), not when the total normal force reaches zero.
  - With the default `allow_attraction = false` the total normal force of a damped collision at $\zeta = 0.98$ reaches zero while $\delta > 0$ ([§8](Damping)), and a reset there would erase the spring while the particles still overlap.
  - LAMMPS also zeroes the history of every pair that is not touching (our reading of `pair_granular.cpp`, 2026-11-24).
- Cap: the clip is at $\mu F_n^\text{el}$ with $F_n^\text{el} = k_n\delta$ under `limit_coulomb = :elastic` (the default), and at $\mu F_n$ with the total normal force under `:total`.
  - Under `:elastic`, a contact whose total normal force is clipped to zero while it still overlaps still carries tangential force.
- Slip and sticking: while the update is clipped $\xi$ sits at the cap, and when a later update is not clipped the contact sticks again with $\xi$ continuing from that value.
- Sliding flag: it is set when the update is clipped and cleared when it is not, stored with $\xi$ for every contact (wall contacts included) and saved in the restart state ([§6](A-packing-that-does-not-converge)).
  - The algorithm reads the flag stored at the end of the previous step, so $\boldsymbol\Gamma$ is fixed before the centered solve.
  - The tangential dashpot therefore lags a slip by one step: it is still on in the first step of a slip and still off in the first step after the contact sticks again (**SoftPack note**).
  - The flag from the cap in the current evaluation would remove the lag and, with `:elastic`, needs only positions, but with `:total` it would depend on the dashpot and need iteration (**SoftPack note**).
- Rotation: every evaluation first projects $\xi$ onto the new tangent plane, which removes its component along the new normal in 3D ([Silbert2001]'s Eq. 5) and multiplies the scalar $\xi$ by $\cos\Delta\theta_c$ in 2D, second order in the contact's rotation per step, so one code path serves both dimensions.
  - Whether the projected vector is rescaled to its old length (LAMMPS does) is not designed.

### Interface between force models and algorithms

The design doc's contract ([§7](https://github.com/ColtonKawamura/SoftPack/blob/main/DECISIONS.md#the-contact-table-and-the-contact-history)): force models (normal law plus friction, holding the contact history) and algorithms exchange positions/rotations and forces/torques, the force model also hands out a table with a row per contact, and velocities never go into the force model.

| Direction or owner | What | Notes |
|---|---|---|
| algorithm → force model | positions $\mathbf x_i$, rotations $\theta_i$ (and the box) | the force model derives overlaps, normals and slip increments $\Delta\xi$ from them |
| force model → algorithm | forces $\mathbf F_i$, torques $T_i$ | the algorithm integrates them |
| force model → algorithm, convergence test, rattler rules | the [contact table](#the-contact-table), one row per contact | rebuilt at every force evaluation, not stored in a restart |
| held by the force model | contact list, history $\xi$ and sliding flag per contact | part of the restart state ([§6](A-packing-that-does-not-converge)) |
| held by the algorithm | velocities, spins, damping settings; FIRE's $\Delta t$, $\alpha$, $N_\pm$ | part of the restart state ([§6](A-packing-that-does-not-converge), [§14](FIRE-settings)) |

A contact dashpot needs contact data that only the force model has and velocities that only the algorithm has (**SoftPack note**). The force model hands out the data and the algorithm adds the velocities, so `damping_model` stays a setting of the algorithm ([§8](Damping)). The other option, passing velocities into the force model, keeps the contact law in one place but moves damping out of the algorithm, ties the force model to the velocity each integrator uses, and still leaves the matrix $\boldsymbol\Gamma$ and the pressure and rattler data to be handed out.

### The contact table

One row per contact, a wall contact counting like a pair contact ([§2](Default-packing#walls)). The columns, with what needs each:

| Column | Needed by |
|---|---|
| the two particles (a particle and a wall for a wall contact) | the contact network of the rattler rules ([§9](Rattler-rules)); which velocities a dashpot uses |
| unit normal $\hat{\mathbf n}$ | the directions of the dashpot forces; the friction cone of the rattler rules ([§9](Rattler-rules)) |
| lever arms $R_i$, $R_j$ | the slip speed and the rotational rows of $\boldsymbol\Gamma$ ([§8](Damping)) |
| branch vector $\boldsymbol\ell$ (a wall contact: from the particle's center to the wall, length $h$) | the pressure ([§2](Default-packing)) |
| normal stiffness $k_n(\delta)$ and tangential stiffness $k_t$ | the critical dashpot values ([§8](Damping)); for `Hertzian` and `Mindlin` they change with the overlap |
| elastic normal force $F_n^\text{el}$ | the pressure ([§2](Default-packing)), $\langle f_n\rangle$ ([§5](Convergence-criterion)), the force floor of the rattler rules ([§9](Rattler-rules)) |
| sliding flag | the tangential dashpot is off while it is set ([§8](Damping)) |

- The algorithm forms $\gamma_n$ and $\gamma_t$ from its damping setting, the two stiffnesses and the masses and moments of inertia it holds, and the relative speeds from its velocities, $\hat{\mathbf n}$ and the lever arms.
  - A wall contact uses the particle mass alone, $M_n = m_i$.
- The centered velocity Verlet also assembles $\boldsymbol\Gamma$ from the rows, because it solves $\left(\mathbf M + \tfrac{\Delta t}{2}\boldsymbol\Gamma\right)\mathbf v_{n+1} = \ldots$ every step ([page](Centered-velocity-Verlet)).
  - $\boldsymbol\Gamma$ changes with the sliding flags, so the flags are read before the solve.
  - The lagged velocity Verlet and the semi-implicit Euler only evaluate each dashpot with the velocity they use.
- The table is not part of the restart state, because it is a function of the positions, the box and the contact history.

## Derivations

### Damped dynamics comes to rest in a static state

Let $E = \tfrac12\dot{\mathbf q}^\top\mathbf M\dot{\mathbf q} + U + \sum_c \tfrac12 k_t\xi_c^2$ be
the kinetic plus elastic energy (Hookean tangential springs). The elastic forces do work
$-\tfrac{d}{dt}(U + \sum_c\tfrac12 k_t\xi_c^2)$ on stuck contacts, the dashpots and drag
remove $\dot{\mathbf q}^\top\boldsymbol\Gamma\dot{\mathbf q} \ge 0$, and sliding removes
$D \ge 0$ ([next derivation](#power-and-energy-with-friction)), so

$$\frac{dE}{dt} = -\dot{\mathbf q}^\top\boldsymbol\Gamma\,\dot{\mathbf q} - D \le 0 .$$

$E$ can only fall, and motion stops only where the elastic forces and torques balance.
Without friction $E = \tfrac12\dot{\mathbf q}^\top\mathbf M\dot{\mathbf q} + U$ is a Lyapunov
function, and the rest state is a stationary point of $U$: a local minimum unless it is a
saddle, which is non-generic and which `RestartTest`
([§5](Convergence-criterion#restarttest)) can detect. With friction the rest state is
any configuration with balanced forces and every contact inside its Coulomb cone; which
one is reached depends on the path. **SoftPack note** (standard energy argument; the
dashpot power is derived in [§8](Damping)).

### Power and energy with friction

Write $E_\text{el} = U + \sum_c\tfrac12 k_t\xi_c^2$ and let $P$ be the power of the elastic
forces and torques on the particles. Summed contact by contact
([§8](Damping)),

$$P = \sum_i\left(\mathbf F_i^\text{el}\cdot\mathbf v_i + T_i^\text{el}\,\omega_i\right) = \sum_c\left(F_n^\text{el}\,v_n + F_t^\text{el}\,v_t\right).$$

Since $\dot\delta = -v_n$ and $dU/d\delta = F_n^\text{el}$, and $F_t^\text{el} = -k_t\xi$,

$$\frac{dE_\text{el}}{dt} = -\sum_c F_n^\text{el}v_n - \sum_c F_t^\text{el}\,\dot\xi_c = -P + \sum_c F_t^\text{el}\left(v_t - \dot\xi_c\right).$$

On a stuck contact $\dot\xi_c = v_t$ and the last term is zero. On a sliding contact the
slip $v_t - \dot\xi_c$ has the sign of $\xi_c$ and $F_t^\text{el} = -\operatorname{sign}(\xi_c)\,\mu F_n^\text{el}$,
so the term is $-\mu F_n^\text{el}\lvert v_t - \dot\xi_c\rvert$. Hence

$$\frac{dE_\text{el}}{dt} = -P - D, \qquad D = \sum_{c\ \text{sliding}}\mu\,F_n^\text{el}\,\lvert v_t - \dot\xi_c\rvert \ge 0 .$$

Without friction, $P = -dU/dt$: FIRE's uphill test is a test on the energy, and FIRE is
a minimizer of $U(\mathbf q)$. With friction $E_\text{el}$ depends on the history $\xi$,
not on $\mathbf q$ alone, so there is no energy function of the configuration for FIRE to
minimize. Checked numerically on one contact ($k_t = 1/3$, $\mu = 0.5$,
$F_n^\text{el} = 10^{-4}$) driven along a closed slip path of amplitude $3\times10^{-4}$
in $2\times10^5$ steps: the work done on the spring minus $D$ equals the change in
$\tfrac12 k_t\xi^2$ to 0.09%. **SoftPack note.**

### The same configuration, different forces

The stretch $\xi$ is a path integral with a cap, so it is not a function of the current
positions. One contact, $k_t = 1/3$, $\mu = 0.5$, $F_n^\text{el} = 10^{-4}$, so the cap is
$\xi_\text{max} = \mu F_n^\text{el}/k_t = 1.5\times10^{-4}$:

| Path of the relative tangential displacement | Final displacement | Final $\xi$ | $F_t^\text{el}$ on $j$ |
|---|---|---|---|
| A: $+1\times10^{-4}$ (stuck throughout) | $+1\times10^{-4}$ | $+1.0\times10^{-4}$ | $-3.33\times10^{-5}$ |
| B: $+3\times10^{-4}$ (slides at the cap), then $-2\times10^{-4}$ | $+1\times10^{-4}$ | $-0.5\times10^{-4}$ | $+1.67\times10^{-5}$ |

Same final configuration, opposite tangential forces. The closed path of the previous
check returns to zero displacement but ends with $\xi = \xi_\text{max}$, a stored force of
$5\times10^{-5}$ where the path started with none. Whatever moves the particles (FIRE's
mixing, its velocity resets, its half step back, its adaptive $\Delta t$, or a dashpot
of one strength or another) therefore enters the forces of the final packing.
[Silbert2001] call the cap a simplification: "This “proportional loading” approximation
[35] is a simplification of the much more complicated and hysteretic behavior of real
contacts [36]." **SoftPack note** (our example; numbers computed).

### Why FIRE with friction is non-standard

- FIRE moves the particles along a path designed to reach a minimum of an energy fast,
  not along a physical trajectory: it rotates the velocity toward the force, zeroes it
  on every uphill step, moves positions back by $\tfrac12\Delta t\,\mathbf v$, and changes
  $\Delta t$ by factors 1.1 and 0.5.
- Without friction this does not matter for the kind of end state: any path that ends
  at rest ends at a stationary point of $U$, a minimum unless it is a non-generic saddle ([above](#power-and-energy-with-friction)).
- With friction it does.
  - The end state is one of a continuum of static states, selected by the slip history of every contact ([above](#the-same-configuration-different-forces)).
  - [Xiong2019]: "the number of contacts for MS packings of frictional disks is below the isostatic value z_iso = 4, and thus there are many solutions for the normal and tangential forces for each fixed network of interparticle contacts."
  - A FIRE-made frictional packing is a valid static packing, but one selected by FIRE's rules and parameters.
- The half step back acts on positions only.
  - Under SoftPack's contract the force model sees the moved positions and books the move as a reverse slip $\Delta\xi$, which no physical motion produced.
  - (An implementation that integrated $\xi$ from velocities instead would miss the move, and $\xi$ would no longer match the contact geometry.)
- No validation: the design doc found no paper that makes frictional packings with
  FIRE, while the papers it cites use damped dynamics (quotes
  [below](#fire-with-friction-is-allowed-and-labeled-non-standard)).

**SoftPack note** for the analysis; the label "non-standard" is the design doc's.

## Defaults and their reasons

### FIRE is the default algorithm

```julia
pack(                   # run the packing
    algorithm = FIRE(   # FIRE minimization, the default algorithm
))                      # end of the FIRE and pack calls
```

**Decision.** Minimize with FIRE ([§2](Default-packing)).

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE()` — minimize with FIRE, the default algorithm ([algorithm = FIRE()](#algorithm--fire)).
- FIRE: introduced in [Bitzek2006]; assessed and implemented in LAMMPS in [Guenole2020].
  - Its settings are in [§14](FIRE-settings).
- The default packing is frictionless ([§2](Default-packing)), where FIRE has a
  well-defined end state (a stationary point of the energy, a minimum unless it is a
  saddle) and known checks
  ([derivation](#power-and-energy-with-friction)).

### Any combination is allowed

```julia
pack(                                                                            # run the packing
    algorithm = DampedDynamics(                                                  # damped Newton dynamics
), law_contact = Hertzian(), friction_model = Mindlin(),                         # closes DampedDynamics; Hertz contacts; Hertz-Mindlin friction
     convergence_criteria = KineticEnergy(), rattlers_criteria = TwoContact())   # kinetic-energy stop test; two-contact rattler rule; ends the pack call
```

**Decision.** Every combination of algorithm, contact law, friction model, target,
convergence test and rattler rule is allowed in one `pack()`. Force models and
algorithms exchange positions/rotations, forces/torques and a table with a row per
contact, and velocities never go into the force model. **SoftPack choice**: the
pieces are small types swapped by dispatch ([§1](Interface-and-naming)), and a
small, fixed interface keeps each one independent of the others. One exception in the design
doc itself: `Mindlin` needs `Hertzian` contacts ([§13](Friction-models)).

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics()` — Newton's equations with contact dashpots ([algorithm = DampedDynamics(...)](#algorithm--dampeddynamics)).
- `law_contact = Hertzian()` — Hertzian contact law, $\alpha = 5/2$, with the default stiffness ([Hertzian contacts](Default-packing#hertzian-contacts)).
- `friction_model = Mindlin()` — Hertz-Mindlin tangential force, which requires `Hertzian` contacts ([Mindlin](Friction-models#mindlincoefficient_friction--)).
- `convergence_criteria = KineticEnergy()` — stop when the mean kinetic energy per particle is below the tolerance ([KineticEnergy](Convergence-criterion#kineticenergytolerance_energy--)).
- `rattlers_criteria = TwoContact()` — remove particles with two or fewer contacts ([TwoContact](Rattler-rules#twocontact)).

### FIRE with friction is allowed and labeled non-standard

```julia
pack(                                  # run the packing
    algorithm = FIRE(                  # FIRE minimization
), friction_model = CundallStrack())   # closes FIRE; friction with FIRE: allowed, recorded, non-standard; ends the pack call
```

**Decision.** FIRE with friction is allowed and recorded, but documented as
non-standard.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE()` — the default algorithm ([algorithm = FIRE()](#algorithm--fire)).
- `friction_model = CundallStrack()` — linear tangential spring at each contact with Coulomb slip ([CundallStrack](Friction-models#cundallstrackcoefficient_friction--)).
- Frictional packings in the literature are made with damped dynamics, not FIRE:
  [Xiong2019] "we minimize the total potential energy U by adding viscous damping forces
  proportional to each disk's velocity"; [Santos2024] use "a Hookean
  spring-dashpot-slider interaction potential (Cundall and Strack, 1979)" with a
  barostat in LAMMPS; [Somfai2007] "The packings are constructed by cooling while slowly
  inflating the particle radii in the presence of a linear damping force";
  [Agnolin2007] "Energy is dissipated thanks to viscous forces in contacts".
- The design doc did not find a paper that makes frictional packings with FIRE (searched 2026-11-18).
  - That is why FIRE + friction is labeled non-standard.
- Why the algorithm matters with friction: [derivations](#why-fire-with-friction-is-non-standard).

### The preparation path is recorded

**Decision.** The algorithm and its damping settings ([§8](Damping)) are part of
the packing's identity and are recorded in every output ([§11](Outputs)).

- [Henkes2010], on the relation between the friction coefficient and $n_m$ (the fraction
  of fully mobilized contacts): "Our simulations indicate that this relation depends
  significantly on the preparation method of the sample, where packings prepared with
  higher viscous damping have larger n_m".
- [Santos2024] explore "four stress-controlled protocols" and "demonstrate
  the strong protocol dependence of frictional granular matter."
- [Xiong2019]: "one can imagine that different protocols for generating
  jammed packings of frictional disks can give rise to MS packings with different
  distributions of sliding contacts, different force solutions for a given contact
  network, or even different types of contact networks."

### The integrator: centered velocity Verlet

```julia
pack(                                             # run the packing
    algorithm = DampedDynamics(                   # damped dynamics instead of the default FIRE
        integrator = :centered_velocity_verlet,   # dashpot on the end-of-step velocity
    )                                             # end of DampedDynamics call
)                                                 # end of pack call
```

**Decision.** The default `integrator` of `DampedDynamics` is the [centered velocity Verlet](Centered-velocity-Verlet), and the [lagged velocity Verlet](Lagged-velocity-Verlet) and the [semi-implicit Euler](Semi-implicit-Euler-for-DampedDynamics) are options.

- **SoftPack choice**: it is the most accurate of the three, and its stable step does not shrink as damping grows.
  - In the one-oscillator test it was second order at $\zeta = 0.01$ to $0.98$, while the other two were first order from $\zeta \approx 0.3$ ([Integrator tests](#integrator-tests)).
- Its cost is a linear solve over the contacts every step.
  - [Samiei2013] find that implicit integration in DEM "enables larger time steps" but "the overall speed up is overruled by higher computational costs of the implicit method".
  - **SoftPack note**: the default is to be checked against that cost on packings, and if the solve dominates, the default changes.
- The lagged form is how LAMMPS evaluates granular dashpots ([LAMMPSreadrestart]).
- Related work on velocity Verlet with velocity-dependent forces: [Golshan2023], [CodeAster], [Martys1999] and [GronbechJensen2013].
- Related work on DEM integrators: [Rougier2004], [Hanley2016], [KruggelEmden2008], [Vyas2025] and [deKlerk2022].
- We did not find a paper that compares these three for relaxing jammed packings with contact dashpots (a few searches, 2026-11-24).

## Options

### DampedDynamics

```julia
pack(                                                                                                                        # run the packing
    algorithm = DampedDynamics(                                                                                              # damped dynamics with its default damping and drag
))                                                                                                                           # end of the DampedDynamics and pack calls
pack(                                                                                                                        # run the packing
    algorithm = DampedDynamics(damping_model = ContactDamping(ratio_damping_normal = 0.98, ratio_damping_tangential = 0.98   # damped dynamics with the defaults written out: contact damping 0.98 in both directions
), drag_model = nothing))                                                                                                    # closes ContactDamping; no drag; ends the DampedDynamics and pack calls
```

**Option.** Newton's equations with contact dashpots
([equation of motion](#damped-dynamics-equation-of-motion)); its damping and drag
settings and their defaults are in [§8](Damping), the time step in
[§12](Time-step). When to use it: for frictional packings, to follow the
literature's method, and whenever the packing should come from physical damped motion.
It is slower than FIRE: on our frictionless probe it took 22,761 steps against FIRE's
1,332 ([Worked numbers](#worked-numbers)); [§5](Convergence-criterion) estimates the
settling time from the slowest mode, $\beta_\text{min} = b\,\omega_\text{min}^2/2$.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics()` — damped dynamics with its default damping and drag ([§8](Damping)).
- `algorithm = DampedDynamics(damping_model = ContactDamping(ratio_damping_normal = 0.98, ratio_damping_tangential = 0.98), drag_model = nothing)` — the same algorithm with the damping and drag defaults written out ([ContactDamping](Damping#contactdampingratio_damping_normal--)).

### Lagged velocity Verlet

```julia
pack(                                           # run the packing
    algorithm = DampedDynamics(                 # damped dynamics instead of the default FIRE
        integrator = :lagged_velocity_verlet,   # dashpot on the half-step velocity
    )                                           # end of DampedDynamics call
)                                               # end of pack call
```

**Option.** Velocity Verlet with the dashpot on the half-step velocity, as LAMMPS does ([page](Lagged-velocity-Verlet)). It is explicit and needs no solve, but its stable step shrinks as damping grows and its restart must store the forces and torques of the last evaluation.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](#damped-dynamics-equation-of-motion).
- `integrator = :lagged_velocity_verlet` — the dashpot uses $\mathbf v_{n+1/2}$ ([page](Lagged-velocity-Verlet)).

### Semi-implicit Euler

```julia
pack(                                         # run the packing
    algorithm = DampedDynamics(               # damped dynamics instead of the default FIRE
        integrator = :semi_implicit_euler,    # kick with the current force, then drift
    )                                         # end of DampedDynamics call
)                                             # end of pack call
```

**Option.** Kick the velocity with the current force, then drift the positions with the new velocity, the integrator FIRE uses by default ([page](Semi-implicit-Euler-for-DampedDynamics)). It is the cheapest, with no half-step state, but it is first order and has the same damping-limited stable step as the lagged form.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](#damped-dynamics-equation-of-motion).
- `integrator = :semi_implicit_euler` — the dashpot uses $\mathbf v_n$ ([page](Semi-implicit-Euler-for-DampedDynamics)).

### FIRE with damping or drag

```julia
pack(                                                    # run the packing
    algorithm = FIRE(damping_model = ContactDamping(     # FIRE with contact damping
), drag_model = StokesDrag(rate_drag_velocity = 0.1)))   # closes ContactDamping; Stokes drag at rate 0.1; ends the FIRE and pack calls
```

**Option.** FIRE accepts the same `damping_model` and `drag_model` settings
([§8](Damping), [§14](FIRE-settings)); any combination is allowed.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(damping_model = ContactDamping(), drag_model = StokesDrag(rate_drag_velocity = 0.1))` — FIRE with contact damping and Stokes drag ([FIRE damping and drag](Damping#firedamping_model---drag_model--)).
  - `damping_model = ContactDamping()` — contact dashpots with the default settings ([ContactDamping](Damping#contactdampingratio_damping_normal--)).
  - `drag_model = StokesDrag(rate_drag_velocity = 0.1)` — Stokes drag with velocity rate 0.1 ([StokesDrag](Damping#stokesdragrate_drag_velocity-rate_drag_spin-active_during)).

## Worked numbers

Default damping constants (Hookean, $m = k = 1$, [§8](Damping)):

| Quantity | Value |
|---|---|
| $M_n$, $M_t$ (equal disks) | 1/2, 1/6 |
| $\omega_c = \sqrt{k/M_n}$ | $1.414/\tau$ |
| $\gamma_n = 0.98\times2\sqrt{kM_n}$ | 1.386 |
| $\gamma_t = 0.98\times2\sqrt{k_tM_t}$ ($k_t = 1/3$) | 0.462 ($= \gamma_n/3$) |
| $b = \gamma_n/k = \gamma_t/k_t = 2\zeta/\omega_c$ | $1.386\,\tau$ |
| $t_\text{col}$, $\Delta t = t_\text{col}/50$ | $2.221\,\tau$, $0.0444\,\tau$ |

The restart probe (Python, not SoftPack code; 64 disks; set-up as in
[§6 Worked numbers](A-packing-that-does-not-converge#worked-numbers): 64 disks,
packing fraction 0.85 in a fixed periodic box, Hookean, `CundallStrack` $\mu = 0.5$ when
frictional, tolerance $10^{-6}$), all runs from the same random start:

| Run | Frictionless: $P$, $z$, steps | Frictional: $P$, $z$, mean $\lvert F_t^\text{el}\rvert/(\mu F_n^\text{el})$, steps |
|---|---|---|
| `DampedDynamics`, $\zeta = 0.98$ | 0.004602, 4.19, 22,761 | 0.02494, 3.94, 0.450, 5,636 |
| `DampedDynamics`, $\zeta = 0.098$ | 0.004087, 4.09, 140,571 | 0.01389, 3.84, 0.243, 36,752 |
| `FIRE` (no damping) | 0.006475, 4.41, 1,332 | 0.02910, 3.94, 0.445, 262 |

($z$ is contacts per particle with rattlers included; no contact was fully mobilized at
the end of any run, so $n_m = 0$ and [Henkes2010]'s $n_m$ trend cannot be tested on this
probe.) From a random, strongly overlapping start, each run ends in a different packing
(different contact sets; highest over lowest pressure 1.58 without friction and 2.10
with friction), with or without friction: the algorithm picks the basin.

The frictional difference shows when two runs start from the same configuration
([§6](A-packing-that-does-not-converge#worked-numbers)): a run continued from the
same mid-run positions, with velocities (and springs) dropped, reaches the same
frictionless packing (same contacts, pressure equal to $7\times10^{-9}$, damped
dynamics) but a different frictional one (pressure 10.3% lower and other contacts with
damped dynamics, 3.5% lower with FIRE). Without friction the end state is fixed by the configuration and the energy;
with friction it also depends on the path. **SoftPack note**: one small probe, not a
statistical study.

### Integrator tests

**SoftPack note**: our own tests of 2026-11-24, with no source. One damped oscillator, $\ddot x = -\omega^2x - 2\zeta\omega\dot x$ with $\omega = 1$, $m = 1$, $x_0 = 1$, $v_0 = 0$, was integrated to $t = 10$ in $N$ steps ($\Delta t = 10/N$) and compared with the exact solution. The stable step is the first $\omega\Delta t$ on a grid of 0.002 where the spectral radius of the update matrix exceeds 1.

| $\zeta$ | formula $2\left(\sqrt{1+\zeta^2}-\zeta\right)$ | lagged | centered | semi-implicit Euler |
|---|---|---|---|---|
| 0 | 2.000 | 2.002 | 2.002 | 2.000 |
| 0.3 | 1.488 | 1.490 | 2.002 | 1.490 |
| 0.7 | 1.041 | 1.042 | 2.002 | 1.042 |
| 0.98 | 0.840 | 0.842 | 2.002 | 0.842 |
| 2 | 0.472 | 0.474 | 2.002 | 0.474 |

The error $\lvert x_N - x_\text{exact}\rvert$ at $t = 10$, with the observed order from $N = 320$ to 640:

| $\zeta$ | $N$ | lagged | centered | semi-implicit Euler |
|---|---|---|---|---|
| 0.3 | 160 | $2.2\times10^{-3}$ | $1.1\times10^{-6}$ | $2.5\times10^{-3}$ |
| 0.3 | 640 | $5.3\times10^{-4}$ | $7.7\times10^{-8}$ | $5.8\times10^{-4}$ |
| 0.3 | order | 1.03 | 1.96 | 1.04 |
| 0.98 | 160 | $3.0\times10^{-4}$ | $3.2\times10^{-6}$ | $2.8\times10^{-4}$ |
| 0.98 | 640 | $7.2\times10^{-5}$ | $2.0\times10^{-7}$ | $7.0\times10^{-5}$ |
| 0.98 | order | 1.01 | 2.00 | 1.01 |
| 0.05 | 160 | $6.0\times10^{-3}$ | $5.2\times10^{-4}$ | $1.6\times10^{-2}$ |
| 0.05 | 640 | $1.4\times10^{-3}$ | $3.2\times10^{-5}$ | $3.9\times10^{-3}$ |
| 0.01 | 160 | $2.4\times10^{-3}$ | $8.0\times10^{-4}$ | $1.8\times10^{-2}$ |
| 0.01 | 640 | $4.4\times10^{-4}$ | $5.0\times10^{-5}$ | $4.3\times10^{-3}$ |

- The centered form is second order at every damping, though its observed order is irregular at coarse steps ($N \le 160$).
- The lagged form and the semi-implicit Euler are first order at $\zeta = 0.3$ and $0.98$, with nearly the same error.
- At weak damping ($\zeta = 0.05$, $0.01$) the lagged form is 2.5 to 10 times more accurate than the semi-implicit Euler.
- The lagged form and the semi-implicit Euler have the same stable step, and for the lagged form it is the central-difference formula with the damping lagged ([CodeAster], §6.2).

A network of 24 degrees of freedom ($\mathbf M = \mathbf I$, a random positive semidefinite $\mathbf K$ scaled to $\omega_\text{max} = 1$) was run with the same update matrices, on a grid of 0.01:

| Damping matrix | formula, slowest bound over the modes | lagged | centered | semi-implicit Euler |
|---|---|---|---|---|
| $\boldsymbol\Gamma = b\mathbf K$, $b = 0$ | 2.000 | 2.01 | 2.01 | 2.01 |
| $b = 0.3$ | 1.722 | 1.73 | 2.01 | 1.73 |
| $b = 1$ | 1.236 | 1.24 | 2.01 | 1.24 |
| $b = 2$ | 0.828 | 0.83 | 2.01 | 0.83 |
| random positive semidefinite $\boldsymbol\Gamma$, 4 matrices | – | 0.95, 0.97, 1.86, 0.94 | 2.01 in all four | the same as lagged |

- With $\boldsymbol\Gamma = b\mathbf K$ the modes decouple, so each follows the one-oscillator bound and the fastest mode sets the step.
- The centered limit stayed at $2/\omega_\text{max}$ for the four non-proportional matrices, which is a test and not a proof.
- Both tests are linear: Hertzian and Mindlin contacts, clipped dashpots and the Coulomb limit were not tested.
- The test scripts are not in the repository.

## Open questions

- How `limit_coulomb = :total` works with the contact table is not designed: its tangential cap uses the total normal force, which includes the normal dashpot that the algorithm computes.
  - One way is a second call to the force model that passes the normal dashpot forces back.
- Whether the contact history is rescaled to its old length after it is projected onto the new tangent plane (LAMMPS does) is not designed.
- How large the one-step lag of the sliding flag makes the tangential overshoot on packings is not measured.
- The cost of writing and reading the contact table, and of assembling $\boldsymbol\Gamma$ from it every step, is not measured.
- How FIRE treats rotations: whether the power, the norm $\lvert\mathbf v\rvert$ and the mixing use spins directly (different units from velocities) or scaled by a radius or by $\sqrt{I/m}$.
  - Our probe mixed them directly.
- How the centered velocity Verlet's linear solve is done (the method, its tolerance, any preconditioner) is not designed.
  - Whether its cost outweighs the longer step on packings is not measured; a benchmark of the three integrators is planned.
- Whether both the lagged velocity Verlet and the semi-implicit Euler are worth keeping is open, because at moderate damping they have the same stable step and nearly the same error ([Integrator tests](#integrator-tests)).
- How the run-time check of [§12](Time-step) estimates the highest frequency of a packing for each integrator is not designed.
- How "non-standard" is recorded: the algorithm and settings are in every output (§7,
  §11), but whether `pack()` also warns or sets a flag for FIRE + friction is not stated.
- §7 allows every combination, but `Mindlin` needs `Hertzian` contacts (§13).
- The compression protocol is part of the preparation path; it is isotropic steps with a minimization after each ([§2](Default-packing#isotropic-compression)).

## Related pages

- [§2 Default packing](Default-packing): FIRE and frictionless contacts as defaults.
- [§5 Convergence criterion](Convergence-criterion): when either algorithm stops.
- [§6 A packing that does not converge](A-packing-that-does-not-converge): the
  state each algorithm needs for exact restarts.
- [§8 Damping](Damping): $\boldsymbol\Gamma$, mode decay, dashpot defaults.
- [§12 Time step](Time-step): $t_\text{col}/50$ and stability.
- [§13 Friction models](Friction-models): the tangential spring, $k_t$, $M_t$.
- [§14 FIRE settings](FIRE-settings): FIRE 2.0 step by step.
- [Centered velocity Verlet](Centered-velocity-Verlet), [Lagged velocity Verlet](Lagged-velocity-Verlet), [Semi-implicit Euler](Semi-implicit-Euler-for-DampedDynamics): the three `DampedDynamics` integrators.
- [Notation](Notation), [References](References).

## References

- **[Agnolin2007]** Ivana Agnolin, Jean-Noël Roux (2007). *Internal states of model isotropic granular packings. I. Assembling process, geometry, and contact networks*. Physical Review E **76**, 061302. [doi:10.1103/physreve.76.061302](https://doi.org/10.1103/physreve.76.061302).
- **[Bitzek2006]** Erik Bitzek, Pekka Koskinen, Franz Gähler, Michael Moseler, Peter Gumbsch (2006). *Structural Relaxation Made Simple*. Physical Review Letters **97**, 170201. [doi:10.1103/physrevlett.97.170201](https://doi.org/10.1103/physrevlett.97.170201).
- **[CodeAster]** Code_Aster developers. *Algorithmes d'intégration directe de l'opérateur DYNA_VIBRA / BASE_CALCUL='PHYS', manual R5.05.02*. <https://code-aster.org/doc/v16/man_r/r5/r5.05.02.pdf>. Accessed 2026-11-24.
- **[deKlerk2022]** David N. de Klerk, Thomas Shire, Zhiwei Gao, Andrew T. McBride, Christopher J. Pearce, Paul Steinmann (2022). *A variational integrator for the Discrete Element Method*. Journal of Computational Physics **462**, 111253. [doi:10.1016/j.jcp.2022.111253](https://doi.org/10.1016/j.jcp.2022.111253).
- **[Golshan2023]** Shahab Golshan, Peter Münch, Rene Gassmöller, Martin Kronbichler, Bruno Blais (2023). *Lethe-DEM: an open-source parallel discrete element solver with load balancing*. Computational Particle Mechanics **10**, 77--96. [doi:10.1007/s40571-022-00478-6](https://doi.org/10.1007/s40571-022-00478-6).
- **[GronbechJensen2013]** Niels Grønbech-Jensen, Oded Farago (2013). *A simple and effective Verlet-type algorithm for simulating Langevin dynamics*. Molecular Physics **111**, 983--991. [doi:10.1080/00268976.2012.760055](https://doi.org/10.1080/00268976.2012.760055).
- **[Guenole2020]** Julien Guénolé, Wolfram G. Nöhring, Aviral Vaid, Frédéric Houllé, Zhuocheng Xie, Aruna Prakash, Erik Bitzek (2020). *Assessment and optimization of the fast inertial relaxation engine (fire) for energy minimization in atomistic simulations and its implementation in lammps*. Computational Materials Science **175**, 109584. [doi:10.1016/j.commatsci.2020.109584](https://doi.org/10.1016/j.commatsci.2020.109584).
- **[Hanley2016]** K. J. Hanley, C. O'Sullivan (2016). *Analytical study of the accuracy of discrete element simulations*. International Journal for Numerical Methods in Engineering **109**, 29--51. [doi:10.1002/nme.5275](https://doi.org/10.1002/nme.5275).
- **[Henkes2010]** S. Henkes, M. van Hecke, W. van Saarloos (2010). *Critical jamming of frictional grains in the generalized isostaticity picture*. EPL (Europhysics Letters) **90**, 14003. [doi:10.1209/0295-5075/90/14003](https://doi.org/10.1209/0295-5075/90/14003).
- **[KruggelEmden2008]** H. Kruggel-Emden, M. Sturm, S. Wirtz, V. Scherer. *Selection of an appropriate time integration scheme for the discrete element method (DEM)*. Computers & Chemical Engineering. [doi:10.1016/j.compchemeng.2007.11.002](https://doi.org/10.1016/j.compchemeng.2007.11.002).
- **[LAMMPSreadrestart]** LAMMPS developers. *LAMMPS documentation: read_restart command*. <https://docs.lammps.org/read_restart.html>. Accessed 2026-11-19.
- **[Martys1999]** N. S. Martys and others (1999). *Velocity Verlet algorithm for dissipative-particle-dynamics-based models of suspensions*. Physical Review E **59**, 3733. [doi:10.1103/PhysRevE.59.3733](https://doi.org/10.1103/PhysRevE.59.3733).
- **[Rougier2004]** E. Rougier, A. Munjiza, N. W. M. John (2004). *Numerical comparison of some explicit time integration schemes used in DEM, FEM/DEM and molecular dynamics*. International Journal for Numerical Methods in Engineering **61**, 856--879. [doi:10.1002/nme.1092](https://doi.org/10.1002/nme.1092).
- **[Samiei2013]** K. Samiei, B. Peters, M. Bolten, A. Frommer (2013). *Assessment of the potentials of implicit integration method in discrete element modelling of granular matter*. Computers & Chemical Engineering **49**, 183--193. [doi:10.1016/j.compchemeng.2012.10.009](https://doi.org/10.1016/j.compchemeng.2012.10.009).
- **[Santos2024]** A. P. Santos, Ishan Srivastava, Leonardo E. Silbert, Jeremy B. Lechman, Gary S. Grest (2024). *Protocol-dependent frictional granular jamming simulations: cyclical, compression, and expansion*. Frontiers in Soft Matter **3**, 1326756. [doi:10.3389/frsfm.2023.1326756](https://doi.org/10.3389/frsfm.2023.1326756).
- **[Silbert2001]** Leonardo E. Silbert, Deniz Ertaş, Gary S. Grest, Thomas C. Halsey, Dov Levine, Steven J. Plimpton (2001). *Granular flow down an inclined plane: Bagnold scaling and rheology*. Physical Review E **64**, 051302. [doi:10.1103/physreve.64.051302](https://doi.org/10.1103/physreve.64.051302).
- **[Somfai2007]** Ellák Somfai, Martin van Hecke, Wouter G. Ellenbroek, Kostya Shundyak, Wim van Saarloos (2007). *Critical and noncritical jamming of frictional grains*. Physical Review E **75**, 020301. [doi:10.1103/physreve.75.020301](https://doi.org/10.1103/physreve.75.020301).
- **[Vyas2025]** Dhairya R. Vyas, Julio M. Ottino, Richard M. Lueptow, Paul B. Umbanhowar (2025). *Improved velocity-Verlet algorithm for the discrete element method*. Computer Physics Communications **310**, 109524. [doi:10.1016/j.cpc.2025.109524](https://doi.org/10.1016/j.cpc.2025.109524).
- **[Xiong2019]** Fansheng Xiong, Philip Wang, Abram H. Clark, Thibault Bertrand, Nicholas T. Ouellette, Mark D. Shattuck, Corey S. O’Hern (2019). *Comparison of shear and compression jammed packings of frictional disks*. Granular Matter **21**, 109. [doi:10.1007/s10035-019-0964-9](https://doi.org/10.1007/s10035-019-0964-9).
