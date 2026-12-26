# 8. Damping

Design decision source: [DECISIONS.md §8](https://github.com/ColtonKawamura/SoftPack/blob/main/DECISIONS.md#8-damping).
Status: pre-release (`0.1.0-DEV`); the engine in `src/` implements the settings on this page.

## Summary

- Damping decides how `pack()` removes kinetic energy so that the particles come to rest in a force‑balanced packing.
- With `algorithm = DampedDynamics()`, the default puts a dashpot on every contact: a normal dashpot on the approach and separation speed and, when friction is on, a tangential dashpot on the sliding speed at the contact point.
- Each dashpot is 0.98 of its own critical value, and the tangential critical value uses the sliding mass, which includes particle rotation.
- The dashpots never make a contact pull, the friction limit applies to the spring forces only, and there is no Stokes drag.
- For Hookean contacts and equal masses these choices make the damping matrix exactly proportional to the unstressed stiffness matrix, so every vibration mode decays on its own, at a rate that goes as the square of its frequency: the lowest‑frequency modes are the last to die.
- FIRE removes energy with its own velocity rules and has no damping by default.
- The options are raw damping rates (`ViscousRate`), one dashpot on the full relative velocity (`RelativeVelocityDamping`), Stokes drag on velocity and spin (`StokesDrag`), and LAMMPS's switches (`allow_attraction = true`, `limit_coulomb = :total`, `ratio_damping_tangential = 0`).
- With `DampedDynamics` the stable step with damping depends on the `integrator`: the default centered velocity Verlet keeps $\omega\,\Delta t \le 2$ at every damping ratio, and the lagged velocity Verlet and the semi-implicit Euler lose stable step as damping grows ([Derivation 10](#10-time-step-with-damping)).
- Damping settings are part of the preparation protocol and are recorded in every output ([§7](Algorithms-and-combinations)).

## Settings

---

### `DampedDynamics(damping_model = …)`

```julia
pack(                                                    # run the packing with the damping settings below
    algorithm = DampedDynamics(                          # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(                  # one dashpot per contact in each direction (default)
            ratio_damping_normal     = 0.98,             # normal dashpot at 98% of its critical value
            ratio_damping_tangential = 0.98,             # tangential dashpot at 98% of its critical value
            mass_tangential          = :with_rotation,   # tangential critical value uses the sliding mass
            allow_attraction         = false,            # dashpot never makes a contact pull
            limit_coulomb            = :elastic,         # friction limit applies to elastic spring forces only
        )                                                # end of ContactDamping call
    )                                                    # end of DampedDynamics call
)                                                        # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations), and the equation of motion is

$$M\ddot{\mathbf{q}} + \Gamma\dot{\mathbf{q}} + K\mathbf{q} = 0$$

where $\Gamma$ is built contact-by-contact from the chosen dashpots.

- `damping_model = ContactDamping(...)` **(default)** — place one dashpot per contact in each active direction, and the damping matrix is

$$\Gamma = \sum_c \left(\gamma_n \mathbf{h}_c\mathbf{h}_c^\top + \gamma_t \mathbf{g}_c\mathbf{g}_c^\top\right)$$

For Hookean contacts and equal masses this is exactly stiffness-proportional ($\Gamma = bK_0$), so every mode decays independently [Agnolin2007]. Alternatives: `ViscousRate(...)`, `RelativeVelocityDamping(...)`, `nothing`.

- `ratio_damping_normal = 0.98` **(default)** — the normal dashpot ratio, 98% of its critical value ([`ContactDamping(ratio_damping_normal = …)`](#contactdampingratio_damping_normal--)).
- `ratio_damping_tangential = 0.98` **(default)** — the tangential dashpot ratio, 98% of its critical value ([`ContactDamping(ratio_damping_tangential = …)`](#contactdampingratio_damping_tangential--)).
- `mass_tangential = :with_rotation` **(default)** — the tangential critical value on the sliding mass ([`ContactDamping(mass_tangential = …)`](#contactdampingmass_tangential--)).
- `allow_attraction = false` **(default)** — the normal dashpot never pulls ([`ContactDamping(allow_attraction = …)`](#contactdampingallow_attraction--)).
- `limit_coulomb = :elastic` **(default)** — the friction limit on elastic forces only ([`ContactDamping(limit_coulomb = …)`](#contactdampinglimit_coulomb--)).

---

### `ContactDamping(ratio_damping_normal = …)`

```julia
pack(                                                    # run the packing with the normal ratio set
    algorithm = DampedDynamics(                          # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(                  # one dashpot per contact in each direction
            ratio_damping_normal     = 0.98,             # normal dashpot at 98% of its critical value (default)
            ratio_damping_tangential = 0.98,             # tangential dashpot at 98% of its critical value
            mass_tangential          = :with_rotation,   # tangential critical value uses the sliding mass
            allow_attraction         = false,            # dashpot never makes a contact pull
            limit_coulomb            = :elastic,         # friction limit applies to elastic spring forces only
        )                                                # end of ContactDamping call
    )                                                    # end of DampedDynamics call
)                                                        # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.

- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations); each contact pair gets a dashpot force in addition to the spring force.

- `damping_model = ContactDamping(...)` — place one dashpot per contact in each active direction (normal always; tangential when friction is on).

- `ratio_damping_normal = 0.98` **(default)** — set the normal dashpot to 98% of the contact's critical value,

$$\gamma_n = \zeta_n \cdot 2\sqrt{k_n M_n}, \qquad \frac{1}{M_n} = \frac{1}{m_i} + \frac{1}{m_j}$$

Using a ratio rather than a raw coefficient gives the same $\zeta_n$ for Hooke and Hertz contacts alike. [Agnolin2007] "The present study being focussed on statics, we generally use a strong dissipation, ζ = 0.98, to approach equilibrium faster."

- `ratio_damping_tangential = 0.98` **(default)** — set the tangential dashpot to 98% of the tangential critical value,

$$\gamma_t = \zeta_t \cdot 2\sqrt{k_t M_t}$$

Matching $\zeta_t = \zeta_n$ ensures $\Gamma = b K_0$ (stiffness-proportional damping), so every mode decays independently at rate $\beta_\ell = b\,\omega_\ell^2/2$. [Somfai2005] damp both directions at the same fraction of critical.

- `mass_tangential = :with_rotation` **(default)** — compute $M_t$ using the full sliding mass including particle spin,

$$\frac{1}{M_t} = \frac{1}{m_i} + \frac{1}{m_j} + \frac{R_i^2}{I_i} + \frac{R_j^2}{I_j}$$

A tangential impulse spins both particles, so slip responds like $M_t < M_n$ ($m/6$ for equal disks). Using $M_n$ instead would make $\zeta_t = \sqrt{3}\,\zeta_n = 1.70$ for disks — overdamped.

- `allow_attraction = false` **(default)** — clip the normal force so the dashpot cannot pull,

$$F_n = \max\!\left(0,\; F_n^\text{el} - \gamma_n v_n\right)$$

[Somfai2005] "We impose that the total radial force, which now also contains the viscous contribution, never becomes attractive." Without this clip, $\zeta = 0.98$ gives restitution $e \approx 2\times10^{-7}$; with the clip, $e = 0.139$.

- `limit_coulomb = :elastic` **(default)** — apply the Coulomb friction limit to elastic forces only,

$$\left|F_t^\text{el}\right| \le \mu F_n^\text{el}$$

A sliding contact carries exactly $\mu F_n^\text{el}$ with the tangential dashpot switched off. [Agnolin2007] "We do not introduce any tangential viscous force, and impose the Coulomb inequality to elastic force components only."

---

### `ContactDamping(ratio_damping_tangential = …)`

```julia
pack(                                          # run the packing with the tangential ratio set
    algorithm = DampedDynamics(                # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(        # contact dashpots, normal and tangential
            ratio_damping_tangential = 0.98,   # tangential dashpot at 98% of its critical value (default)
        )                                      # end of ContactDamping call
    )                                          # end of DampedDynamics call
)                                              # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots; see [`ContactDamping(ratio_damping_normal = …)`](#contactdampingratio_damping_normal--) for the full parameter list.
- `ratio_damping_tangential = 0.98` **(default)** — set the tangential dashpot to 98% of its critical value,

$$\gamma_t = \zeta_t \cdot 2\sqrt{k_t M_t}$$

Applies when friction is on. Matching $\zeta_t = \zeta_n$ keeps $\Gamma = bK_0$; every mode decays independently at $\beta_\ell = b\omega_\ell^2/2$ [Somfai2005]. Setting `ratio_damping_tangential = 0` removes the tangential dashpot entirely [Agnolin2007].

---

### `ContactDamping(mass_tangential = …)`

```julia
pack(                                           # run the packing with the sliding-mass critical value
    algorithm = DampedDynamics(                 # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(         # contact dashpots
            mass_tangential = :with_rotation,   # tangential critical value uses the sliding mass (default)
        )                                       # end of ContactDamping call
    )                                           # end of DampedDynamics call
)                                               # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `mass_tangential = :with_rotation` **(default)** — compute $M_t$ using the full sliding mass including particle spin,

$$\frac{1}{M_t} = \frac{1}{m_i} + \frac{1}{m_j} + \frac{R_i^2}{I_i} + \frac{R_j^2}{I_j}$$

A tangential impulse spins both particles; slip responds like $M_t < M_n$ ($m/6$ for equal disks, $m/7$ for spheres). One ratio $\zeta$ then gives one physical damping ratio in each direction. Alternative `:pair` uses only $M_n$, making $\zeta_t = \sqrt{3}\,\zeta_n = 1.70$ for disks — overdamped.

---

### `ContactDamping(allow_attraction = …)`

```julia
pack(                                     # run the packing with the dashpot unable to pull
    algorithm = DampedDynamics(           # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(   # contact dashpots
            allow_attraction = false,     # normal force clipped so the dashpot never pulls (default)
        )                                 # end of ContactDamping call
    )                                     # end of DampedDynamics call
)                                         # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `allow_attraction = false` **(default)** — clip the normal force so the dashpot cannot pull,

$$F_n = \max\!\left(0,\; F_n^\text{el} - \gamma_n v_n\right)$$

[Somfai2005] "We impose that the total radial force, which now also contains the viscous contribution, never becomes attractive." SoftPack's particles are cohesionless; a pulling dashpot is an artifact. The clip changes restitution: at $\zeta = 0.98$, $e = 0.139$ instead of $2\times10^{-7}$. Setting `allow_attraction = true` restores LAMMPS behavior without `limit_damping`.

---

### `ContactDamping(limit_coulomb = …)`

```julia
pack(                                     # run the packing with the elastic friction limit
    algorithm = DampedDynamics(           # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(   # contact dashpots
            limit_coulomb = :elastic,     # friction limit applies to elastic forces only (default)
        )                                 # end of ContactDamping call
    )                                     # end of DampedDynamics call
)                                         # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `limit_coulomb = :elastic` **(default)** — apply the Coulomb limit to elastic tangential forces only,

$$\left|F_t^\text{el}\right| \le \mu F_n^\text{el}$$

A sliding contact carries exactly $\mu F_n^\text{el}$ with the tangential dashpot switched off. At rest every dashpot is zero; the finished packing's forces satisfy the Coulomb limit exactly [Agnolin2007]. Alternative `:total` caps the total force $|F_t| \le \mu F_n$ (LAMMPS behavior [LAMMPSgran]).

---

### `DampedDynamics(drag_model = …)`

```julia
pack(                             # run the packing with no Stokes drag
    algorithm = DampedDynamics(   # damped dynamics instead of the default FIRE
        drag_model = nothing,     # no Stokes drag on particle velocities or spins (default)
    )                             # end of DampedDynamics call
)                                 # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `drag_model = nothing` **(default)** — no Stokes drag on particle velocities or spins.
  - Energy leaves only through contacts; no drag on uniform drift; low-frequency modes ring rather than creep (Derivation 4). **SoftPack choice.**

Alternative: `StokesDrag(rate_drag_velocity = rate, ...)` adds force $\mathbf{F} = -a_v m \mathbf{v}$ and torque $\mathbf{T} = -a_s I \boldsymbol\omega$ [Shimada2026, Xiong2019]. See [`StokesDrag`](#stokesdragrate_drag_velocity-rate_drag_spin-active_during) below.

---

### `FIRE(damping_model = …, drag_model = …)`

```julia
pack(                              # run the packing with FIRE
    algorithm = FIRE(              # FIRE minimization, the default algorithm
        damping_model = nothing,   # no contact dashpots added (default)
        drag_model    = nothing,   # no Stokes drag (default)
    )                              # end of FIRE call
)                                  # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings); steers velocities toward the net force and zeroes them when motion turns uphill.
- `damping_model = nothing` **(default)** — no contact dashpots added.
  - FIRE removes energy through its own velocity-rescaling rules, so a run stops without dashpots. **SoftPack choice**: [Guenole2020] state the velocity reset, not that dashpots are unnecessary.
- `drag_model = nothing` **(default)** — no Stokes drag.
  - Both keywords accept the same values as `DampedDynamics` if added.

---

### `ViscousRate(normal, tangential)`

```julia
pack(                                        # run the packing with fixed-rate dashpots
    algorithm = DampedDynamics(              # damped dynamics instead of the default FIRE
        damping_model = ViscousRate(         # fixed-coefficient dashpots on the pair mass
            rate_damping_normal     = 0.5,   # normal dashpot rate, in units of 1/tau
            rate_damping_tangential = 0.5,   # tangential dashpot rate, in units of 1/tau
        )                                    # end of ViscousRate call
    )                                        # end of DampedDynamics call
)                                            # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ViscousRate(...)` — fixed-coefficient dashpots: $\gamma = M_n r$ in each direction (pair mass, as LAMMPS does).
  - Differs from `ContactDamping` in that the coefficient is fixed rather than a fraction of critical.
- `rate_damping_normal = 0.5` — normal dashpot rate $r_n = 0.5$ in units of $1/\tau$, $\tau = \sqrt{m_\text{ref}/k}$.
- `rate_damping_tangential = 0.5` — tangential dashpot rate $r_t = 0.5$ in units of $1/\tau$.

$$\gamma_n = M_n r_n, \qquad \gamma_t = M_n r_t$$

For equal masses ($M_n = m/2$): $\zeta_n = 0.177$, restitution 0.606 with `allow_attraction = false`. [Santos2024] use $r_n = r_s = 0.5/\tau$. Takes the same `allow_attraction` and `limit_coulomb` keywords as `ContactDamping`.

---

### `RelativeVelocityDamping(rate)`

```julia
pack(                                              # run the packing with relative-velocity damping
    algorithm = DampedDynamics(                    # damped dynamics instead of the default FIRE
        damping_model = RelativeVelocityDamping(   # one dashpot on the full relative velocity
            rate_damping = 0.5,                    # dashpot rate, in units of 1/tau
        )                                          # end of RelativeVelocityDamping call
    )                                              # end of DampedDynamics call
)                                                  # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = RelativeVelocityDamping(...)` — one dashpot on the full relative velocity of two centers (no spin, no torque),

$$\mathbf{F}_{ij} = -\gamma(\mathbf{v}_i - \mathbf{v}_j), \qquad \gamma = M_n r$$

The CD model of [Vagberg2014] (vs CD$_n$ for `ContactDamping`/`ViscousRate` without friction). Never stiffness-proportional; sliding low-frequency modes creep near jamming (Derivation 7). Use to match a later simulation that damps the full relative velocity.

- `rate_damping = 0.5` — rate $r = 0.5$ in units of $1/\tau$.
  - Takes the same `allow_attraction` and `limit_coulomb` keywords.

---

### `StokesDrag(rate_drag_velocity, rate_drag_spin, active_during)`

```julia
pack(                                       # run the packing with Stokes drag on every particle
    algorithm = DampedDynamics(             # damped dynamics instead of the default FIRE
        drag_model = StokesDrag(            # global Stokes drag on velocity and spin
            rate_drag_velocity = rate,      # drag rate on velocity; required, no default
            rate_drag_spin     = rate,      # drag rate on spin; defaults to the velocity rate
            active_during      = :always,   # drag on for the whole run
        )                                   # end of StokesDrag call
    )                                       # end of DampedDynamics call
)                                           # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `drag_model = StokesDrag(...)` — global Stokes drag: force $\mathbf{F} = -a_v m \mathbf{v}$ and torque $\mathbf{T} = -a_s I \boldsymbol\omega$ on every particle (the mass-proportional $a\mathbf{M}$ Rayleigh term, Derivation 4).
- `rate_drag_velocity = rate` — **required; no default.**
  - The right size depends on the packing's soft-mode frequencies (which change with pressure and system size).
  - [Xiong2019] chose theirs "so that the dynamics are in the overdamped limit."
  - Modes with $\omega_\ell < a/2$ are overdamped and relax at $\sim\omega_\ell^2/a$.
- `rate_drag_spin = rate` — torque rate; defaults to `rate_drag_velocity` so translation and rotation of a free particle decay at the same rate ($\Gamma = aM$).
  - Set separately as [Shimada2026] do.
- `active_during = :always` — drag on for the whole run [Shimada2026, Xiong2019].
  - Alternative: `active_during = :compression` switches drag off once the target pressure is reached [Somfai2007].

`ViscousRate`, `RelativeVelocityDamping` and `StokesDrag` take the same `allow_attraction` and `limit_coulomb` keywords as `ContactDamping`.

## Model

### Contact kinematics

Two particles $i$ and $j$ touch. They have masses $m_i$, $m_j$, radii $R_i$, $R_j$,
moments of inertia $I_i$, $I_j$ ($I = \kappa mR^2$ with $\kappa = 1/2$ in 2D, for disks, and $2/5$ in 3D, for
spheres; [§4](Mass)), center velocities $\mathbf v_i$, $\mathbf v_j$ and spins
$\boldsymbol\omega_i$, $\boldsymbol\omega_j$ (bold: a spin vector; plain $\omega$ is an
angular frequency on this page). In 2D the spin is $\boldsymbol\omega_i = \dot\theta_i\,\hat{\mathbf z}$, with $\theta_i$ the rotation angle. The unit normal
$\hat{\mathbf n}$ points from $i$ to $j$, the 2D unit tangent is $\hat{\mathbf t} = \hat{\mathbf z}\times\hat{\mathbf n} = (-n_y, n_x)$, and the overlap is $\delta = R_i + R_j - r_{ij}$, with $r_{ij}$ the center distance.

A dashpot acts on one of two contact speeds:

$$
v_n = \hat{\mathbf n}\cdot(\mathbf v_j - \mathbf v_i) = -\dot\delta,
\qquad
v_t = \hat{\mathbf t}\cdot(\mathbf v_j - \mathbf v_i) - R_j\dot\theta_j - R_i\dot\theta_i .
$$

- $v_n$ is the separation speed, positive when the particles move apart.
- $v_t$ is the slip speed.
  - The contact point of $j$ sits at $\mathbf r_j - R_j\hat{\mathbf n}$
  and moves with $\mathbf v_j + \boldsymbol\omega_j\times(-R_j\hat{\mathbf n}) = \mathbf v_j - R_j\dot\theta_j\hat{\mathbf t}$.
  - The contact point of $i$ sits at $\mathbf r_i + R_i\hat{\mathbf n}$ and moves with $\mathbf v_i + R_i\dot\theta_i\hat{\mathbf t}$.
  - Their
  difference along $\hat{\mathbf t}$ is $v_t$.
- In 3D the slip velocity is the vector $\mathbf v_s = (\mathbf I_3 - \hat{\mathbf n}\hat{\mathbf n}^\top)(\mathbf v_j - \mathbf v_i) - (R_i\boldsymbol\omega_i + R_j\boldsymbol\omega_j)\times\hat{\mathbf n}$, with two tangential components; in 2D it is
  $v_t\hat{\mathbf t}$.

### Contact forces

The force on $j$ is $F_n\hat{\mathbf n} + F_t\hat{\mathbf t}$; the force on $i$ is the
opposite. With the default `allow_attraction = false`,

$$
F_n = \max\left(0,\; F_n^\text{el} - \gamma_n v_n\right),
\qquad
F_t = F_t^\text{el} - \gamma_t v_t \quad\text{(stuck contact)}.
$$

- $F_n^\text{el} = k\,\delta^{\alpha-1}$ is the elastic normal force of the contact law
  ($\alpha = 2$ Hooke, $5/2$ Hertz; [§2](Default-packing)), and $k_n = dF_n^\text{el}/d\delta$ its stiffness: $k_n = k$ for Hooke, $k_n = \tfrac32 k\,\delta^{1/2}$
  for Hertz.
- $F_t^\text{el} = -k_t\,\xi$ is the tangential spring force ([§13](Friction-models)),
  with $\xi$ the spring's stretch ($\dot\xi = v_t$ while the contact is stuck) and $k_t$
  its stiffness.
- $\gamma_n$, $\gamma_t$ are the dashpot coefficients (force per velocity).
- The tangential force makes torques.
  - About $\hat{\mathbf z}$: $T_j = (-R_j\hat{\mathbf n})\times(F_t\hat{\mathbf t}) = -R_jF_t$ and $T_i = (R_i\hat{\mathbf n})\times(-F_t\hat{\mathbf t}) = -R_iF_t$.

The power of these forces on the two particles is

$$
\begin{aligned}
P_c &= (F_n\hat{\mathbf n} + F_t\hat{\mathbf t})\cdot(\mathbf v_j - \mathbf v_i) - R_jF_t\dot\theta_j - R_iF_t\dot\theta_i \\
&= F_n v_n + F_t v_t ,
\end{aligned}
$$

so the dashpots remove energy at the rate $\gamma_n v_n^2 + \gamma_t v_t^2 \ge 0$, and the
springs exchange it with the stored energy ($F_n^\text{el}v_n = -F_n^\text{el}\dot\delta$).

### Energy-loss channels

| Channel | What it damps | What it leaves undamped | Setting |
|---|---|---|---|
| Normal contact dashpot | Approach and separation speed $v_n$ of touching particles | Sliding, rolling, uniform drift | `ContactDamping(ratio_damping_normal = ...)` |
| Tangential contact dashpot | Slip speed $v_t$ at the contact point (friction on only) | Pure rolling ($v_t = 0$), uniform drift | `ContactDamping(ratio_damping_tangential = ...)` |
| Relative-velocity dashpot | Full relative velocity $\mathbf v_i - \mathbf v_j$ of the two centers, one rate for both directions (friction on or off) | A particle spinning in place, uniform drift | `RelativeVelocityDamping(rate_damping = ...)` |
| Stokes drag on velocity | Each particle's absolute velocity | Nothing translational; it also damps uniform drift | `StokesDrag(rate_drag_velocity = ...)` |
| Stokes drag on spin | Each particle's absolute spin | Nothing rotational | `StokesDrag(rate_drag_spin = ...)` |
| Coulomb sliding | Sliding contacts | Stuck contacts | not a setting; part of friction |

The first two columns and the settings are the design doc's; the "leaves undamped"
column follows from the contact speeds above and is checked in
[Spin and rolling](#8-spin-and-rolling).

### Linearized equations of motion

Collect every coordinate in one vector $\mathbf q$: positions, and rotation angles when
friction is on. Small motions about a packing obey

$$
\mathbf M\ddot{\mathbf q} + \boldsymbol\Gamma\dot{\mathbf q} + \mathbf K\mathbf q = 0 .
$$

- $\mathbf M$ is the diagonal mass matrix: $m_i$ on each translational coordinate,
  $I_i$ on each rotation.
- For contact $c$, write $v_n = \mathbf h_c^\top\dot{\mathbf q}$ and $v_t = \mathbf g_c^\top\dot{\mathbf q}$.
  - In 2D, $\mathbf h_c$ has $-\hat{\mathbf n}$ on $i$'s position,
  $+\hat{\mathbf n}$ on $j$'s, and zero elsewhere; $\mathbf g_c$ has $-(t_x, t_y, R_i)$ on
  $i$'s $(x, y, \theta)$ and $(t_x, t_y, -R_j)$ on $j$'s.
- The unstressed stiffness matrix and the damping matrix are built from the same
  vectors:

$$
\mathbf K_0 = \sum_c\left(k_n\,\mathbf h_c\mathbf h_c^\top + k_t\,\mathbf g_c\mathbf g_c^\top\right),
\qquad
\boldsymbol\Gamma = \sum_c\left(\gamma_n\,\mathbf h_c\mathbf h_c^\top + \gamma_t\,\mathbf g_c\mathbf g_c^\top\right).
$$

- $\dot{\mathbf q}^\top\boldsymbol\Gamma\dot{\mathbf q} = \sum_c(\gamma_n v_n^2 + \gamma_t v_t^2)$ is the dissipated power, so $\boldsymbol\Gamma$ is symmetric and positive
  semidefinite.
- Without friction, $\mathbf h_c\mathbf h_c^\top = \mathbf L^{(c)}\otimes\hat{\mathbf n}\hat{\mathbf n}^\top$, where $\mathbf L^{(c)}$ is the $N\times N$ contact Laplacian
  with entries $+1$ at $(i,i)$ and $(j,j)$ and $-1$ at $(i,j)$ and $(j,i)$.
  - So $\mathbf K_0 = k_n\sum_c\mathbf L^{(c)}\otimes\hat{\mathbf n}\hat{\mathbf n}^\top$.
- The full Hessian $\mathbf K$ adds a stress term to $\mathbf K_0$.
  - For a frictionless
  pair it is $-\sum_c (F_n^\text{el}/r_{ij})\,\mathbf L^{(c)}\otimes(\mathbf I_D - \hat{\mathbf n}\hat{\mathbf n}^\top)$, with $\mathbf I_D$ the $D\times D$ identity and $D$
  the dimension.
  - The dashpots follow $\mathbf K_0$, not $\mathbf K$.

From here on every matrix is mass-weighted, $\mathbf A \to \mathbf M^{-1/2}\mathbf A\,\mathbf M^{-1/2}$, and keeps its symbol, as in the design doc. The undamped modes
are $\mathbf K_0|v_\ell\rangle = \omega_\ell^2|v_\ell\rangle$, with orthonormal unit
vectors $|v_\ell\rangle$, mode index $\ell$ and angular frequency $\omega_\ell$. A damped
motion $\propto e^{\lambda t}|u\rangle$ solves the quadratic eigenvalue problem (QEP)

$$
\left(\lambda^2\,\mathbf I + \lambda\,\boldsymbol\Gamma + \mathbf K_0\right)|u\rangle = 0 ,
$$

and a mode decays at $\beta_\ell = -\mathrm{Re}\,\lambda_\ell$, with damping ratio $\zeta_\ell = \beta_\ell/\omega_\ell$.

## Derivations

### 1. One contact: critical damping, damping ratio, restitution

For an isolated pair, Newton's law along $\hat{\mathbf n}$ gives $m_j\,\hat{\mathbf n}\cdot\dot{\mathbf v}\_j = F_n$ and $m_i\,\hat{\mathbf n}\cdot\dot{\mathbf v}\_i = -F_n$, so
$\dot v_n = F_n(1/m_i + 1/m_j) = F_n/M_n$. With $\ddot\delta = -\dot v_n$ and a Hookean
contact that pushes ($F_n = k_n\delta + \gamma_n\dot\delta > 0$),

$$
M_n\ddot\delta + \gamma_n\dot\delta + k_n\delta = 0,
\qquad
\frac{1}{M_n} = \frac{1}{m_i} + \frac{1}{m_j}.
$$

This is the damped oscillator $m\ddot x + \gamma\dot x + kx = 0$. With $x \propto e^{\lambda t}$, $m\lambda^2 + \gamma\lambda + k = 0$, so

$$
\lambda = \frac{-\gamma \pm \sqrt{\gamma^2 - 4km}}{2m}
= \omega\left(-\zeta \pm \sqrt{\zeta^2 - 1}\right),
\qquad
\omega = \sqrt{k/m},\quad
\zeta = \frac{\gamma}{\gamma_\text{crit}},\quad
\gamma_\text{crit} = 2\sqrt{km}.
$$

- At $\gamma = \gamma_\text{crit}$ the square root vanishes: the fastest return without
  oscillation.
  - That defines the critical coefficient and the damping ratio $\zeta$.
- For $\zeta < 1$ the motion oscillates at $\omega_d = \omega\sqrt{1-\zeta^2}$ and decays at
  $\zeta\omega$.

**Restitution.** A collision starts with $\delta(0) = 0$ and $\dot\delta(0) = v_0 > 0$.
Then

$$
\delta(t) = \frac{v_0}{\omega_d}\,e^{-\zeta\omega t}\sin\omega_d t,
\qquad
\dot\delta(t) = \frac{v_0}{\omega_d}\,e^{-\zeta\omega t}\left(\omega_d\cos\omega_d t - \zeta\omega\sin\omega_d t\right),
$$

and the restitution coefficient is $e = -\dot\delta(t_\text{end})/v_0$. It depends on when
the contact ends.

- If the dashpot may pull (`allow_attraction = true`), the contact ends when $\delta$ returns
  to zero, at $\omega_d t_\text{end} = \pi$:

$$
e = \exp\left(-\frac{\pi\zeta}{\sqrt{1-\zeta^2}}\right).
$$

- With the default `allow_attraction = false`, the force $k_n\delta + \gamma_n\dot\delta$ reaches
  zero while $\delta > 0$ (at $\delta = 0$ it would be $\gamma_n\dot\delta < 0$).
  - After that
  the clipped force stays zero, because $k_n\delta$ keeps falling while $\dot\delta$ no
  longer changes, and the particles leave with the speed they have.
  - Write $\zeta = \cos\varphi_\zeta$, $\sqrt{1-\zeta^2} = \sin\varphi_\zeta$ ($0 < \varphi_\zeta < \pi/2$).
  - The
  condition $\omega^2\delta + 2\zeta\omega\dot\delta = 0$ becomes $\sin(2\varphi_\zeta - \omega_d t) = 0$, so $\omega_d t_\text{end} = 2\varphi_\zeta$, and there $\omega_d\cos 2\varphi_\zeta - \zeta\omega\sin 2\varphi_\zeta = -\omega\sin\varphi_\zeta = -\omega_d$, hence

$$
e = e^{-\zeta\omega t_\text{end}} = \exp\left(-\frac{2\zeta\arccos\zeta}{\sqrt{1-\zeta^2}}\right),
$$

  which tends to $e^{-2} \approx 0.135$ at $\zeta = 1$ and continues as
  $\exp\left(-2\zeta\,\mathrm{arccosh}\,\zeta/\sqrt{\zeta^2-1}\right)$ for $\zeta > 1$.

| $\zeta$ | $e$, `allow_attraction = true` | $e$, `allow_attraction = false` |
|---|---|---|
| 0.98 (default) | $1.9\times10^{-7}$ | 0.139 |
| 0.20 | 0.527 | 0.572 |
| 0.177 (`ViscousRate` default, equal masses) | 0.569 | 0.606 |

Both columns were checked by integrating the equation of motion numerically (agreement
to four digits). That the end of contact must be where the force vanishes, and that
this raises $e$, is the point of [Schwager2007]: "It is clear that once the force
becomes zero, the collision is finished", and "In agreement with the repulsive
character of the interaction force, the coefficient of restitution is always well
defined and non-zero." The closed form above is **SoftPack note** (our derivation).
Either way $e$ depends only on $\zeta$, not on the impact speed.

### 2. Normal and tangential effective masses

Give the pair equal and opposite impulses at the contact point, $+J\hat{\mathbf e}$ on $j$
and $-J\hat{\mathbf e}$ on $i$, and ask how much the contact speed changes.

- Normal, $\hat{\mathbf e} = \hat{\mathbf n}$: the impulse passes through both centers, so
  there is no spin.
  - $\Delta v_n = J(1/m_j + 1/m_i) = J/M_n$.
- Tangential, $\hat{\mathbf e} = \hat{\mathbf t}$: the centers change velocity by
  $\Delta\mathbf v_j = J\hat{\mathbf t}/m_j$ and $\Delta\mathbf v_i = -J\hat{\mathbf t}/m_i$.
  - The angular impulses are $(-R_j\hat{\mathbf n})\times(J\hat{\mathbf t}) = -R_jJ\,\hat{\mathbf z}$ and $(R_i\hat{\mathbf n})\times(-J\hat{\mathbf t}) = -R_iJ\,\hat{\mathbf z}$, so
  $\Delta\dot\theta_j = -R_jJ/I_j$ and $\Delta\dot\theta_i = -R_iJ/I_i$.
  - Into $v_t$:

$$
\Delta v_t = \hat{\mathbf t}\cdot(\Delta\mathbf v_j - \Delta\mathbf v_i) - R_j\Delta\dot\theta_j - R_i\Delta\dot\theta_i
= J\left(\frac{1}{m_i} + \frac{1}{m_j} + \frac{R_i^2}{I_i} + \frac{R_j^2}{I_j}\right) \equiv \frac{J}{M_t}.
$$

- A normal impulse leaves $v_t$ unchanged and a tangential one leaves $v_n$ unchanged,
  so for one stuck contact the two directions are independent oscillators: $M_n\ddot\delta + \gamma_n\dot\delta + k_n\delta = 0$ and $M_t\ddot\xi + \gamma_t\dot\xi + k_t\xi = 0$.
- The tangential force pushes and spins both particles, so the slip responds like a
  lighter mass than the pair.

Values ($R^2/I = 2/m$ for a disk in 2D, $5/(2m)$ for a sphere in 3D):

| Pair | $M_n$ | $M_t$ | $M_n/M_t$ |
|---|---|---|---|
| Equal disks, mass $m$ | $m/2$ | $m/6$ | 3 |
| Equal spheres, mass $m$ | $m/2$ | $m/7$ | 3.5 |
| Uniform disks, any masses | $(1/m_i + 1/m_j)^{-1}$ | $M_n/3$ | 3 |

The impulse calculation was checked numerically for random masses, radii and contact
angles: $\Delta v_t/J$ matches $1/M_t$ to machine precision, and the cross responses
are zero. **SoftPack note** (rigid-body mechanics of two particles).

### 3. Critical values in the two directions

Each direction has its own critical coefficient,

$$
\gamma_{n,\text{crit}} = 2\sqrt{k_n M_n},
\qquad
\gamma_{t,\text{crit}} = 2\sqrt{k_t M_t},
$$

and `ContactDamping` sets $\gamma_n = \zeta_n\gamma_{n,\text{crit}}$, $\gamma_t = \zeta_t\gamma_{t,\text{crit}}$, with $\zeta_n$ = `ratio_damping_normal` and $\zeta_t$ = `ratio_damping_tangential`.

- **Same ratio, different coefficients.** At $\zeta_n = \zeta_t$,
  $\gamma_t/\gamma_n = \sqrt{k_tM_t/(k_nM_n)}$.
  - With `ratio_stiffness = :matched`
  ([§13](Friction-models)), $k_t/k_n = 1/(1 + mR^2/I) = M_t/M_n$ for equal
  particles, so $\gamma_t/\gamma_n = M_t/M_n$: $1/3$ for disks, $2/7$ for spheres.
- **Same coefficient, different ratios.** One shared $\gamma$ gives $\zeta_t/\zeta_n = \sqrt{k_nM_n/(k_tM_t)} = M_n/M_t$ at matched stiffness: $\zeta_t = 3\zeta_n$ for disks and
  $3.5\,\zeta_n$ for spheres.
- **Ratio on the pair mass** (`mass_tangential = :pair`): $\gamma_t = 2\zeta\sqrt{k_tM_n}$
  is $\zeta\sqrt{M_n/M_t}$ of the true critical value: $\sqrt3\,\zeta$ for disks
  ($0.98 \to 1.70$) and $\sqrt{3.5}\,\zeta$ for spheres ($0.98 \to 1.83$).
- At matched stiffness both directions of a contact vibrate at the same frequency,
  $\omega_c = \sqrt{k_n/M_n} = \sqrt{k_t/M_t}$, the contact frequency.

### 4. Rayleigh damping: each mode is a damped oscillator

Rayleigh damping is a damping matrix of the form $\boldsymbol\Gamma = a\mathbf M + b\mathbf K_0$; mass-weighted, $\boldsymbol\Gamma = a\mathbf I + b\mathbf K_0$. Expand a
motion in the undamped modes, $|u(t)\rangle = \sum_\ell q_\ell(t)|v_\ell\rangle$, and project
the equation of motion onto $\langle v_\ell|$. Because $\langle v_\ell|(a\mathbf I + b\mathbf K_0)|v_m\rangle = (a + b\,\omega_\ell^2)\,\delta_{\ell m}$, no mode couples to another:

$$
\ddot q_\ell + \left(a + b\,\omega_\ell^2\right)\dot q_\ell + \omega_\ell^2\,q_\ell = 0,
\qquad
\lambda_\ell^2 + \left(a + b\,\omega_\ell^2\right)\lambda_\ell + \omega_\ell^2 = 0 .
$$

The roots are $\lambda_\ell = -\beta_\ell \pm \sqrt{\beta_\ell^2 - \omega_\ell^2}$ with $\beta_\ell = (a + b\,\omega_\ell^2)/2$. While $\beta_\ell < \omega_\ell$ the mode is underdamped and decays
at $\beta_\ell$, with $\zeta_\ell = \beta_\ell/\omega_\ell$.

- **Contact damping is the $b$ term** ($a = 0$).
  - A Hookean dashpot set as a ratio has
  $b = \gamma/k = 2\zeta\sqrt{kM}/k = 2\zeta/\omega_c$, then

$$
\beta_\ell = \frac{b\,\omega_\ell^2}{2} = \frac{\zeta\,\omega_\ell^2}{\omega_c},
\qquad
\zeta_\ell = \zeta\,\frac{\omega_\ell}{\omega_c} .
$$

  The lowest-frequency modes ring with $\zeta_\ell \ll 1$ and decay as $\omega_\ell^2$: they die last.
  - Modes above $\omega_c/\zeta$ ($1.02\,\omega_c$ at $\zeta = 0.98$) are overdamped.
- **Stokes drag is the $a$ term** ($b = 0$), with $a$ the drag rate.
  - Every underdamped
  mode decays at $\beta_\ell = a/2$, and $\zeta_\ell = a/(2\omega_\ell)$.
  - Modes with $\omega_\ell < a/2$ are overdamped; their slow root is

$$
\lambda_\ell = -\frac a2 + \sqrt{\frac{a^2}{4} - \omega_\ell^2} \approx -\frac{\omega_\ell^2}{a}
\qquad (\omega_\ell \ll a/2),
$$

  so they creep, relaxing at about $\omega_\ell^2/a$, which also goes to zero with
  $\omega_\ell$.
- **A particle touching nothing is a zero mode** of $\mathbf K_0$, so the $b$ term gives it no
  damping and its velocity is constant. **SoftPack note.**
  - With `drag_model = nothing` such a particle drifts forever, and a `KineticEnergy()` test can never pass however well the packing is force-balanced.
  - The force tests do not see a uniform drift, which is why they are the default.
  - Drag, the $a$ term, damps every particle, free ones included.
- `StokesDrag` with `rate_drag_spin = rate_drag_velocity` applies $-a\,m_i\mathbf v_i$ and $-a\,I_i\boldsymbol\omega_i$,
  which is exactly $a\mathbf M$.
  - A different spin rate makes the rotational block
  $a_s I_i$ and the drag is no longer proportional to $\mathbf M$.

Under both channels the decay rate vanishes as $\omega_\ell \to 0$, so the
lowest-frequency modes are the last motion left when a run nears its stopping rule
([§5](Convergence-criterion)). **SoftPack note** (standard result for Rayleigh
damping; not taken from a cited paper).

### 5. Decay rate of a mode when the damping is not proportional

When $\boldsymbol\Gamma$ is not of Rayleigh form the modes mix, but for weak damping each
mode's decay rate still follows from its own diagonal element. Put $\lambda = i\omega_\ell + \lambda_1$ and $|u\rangle = |v_\ell\rangle + |u_1\rangle$ into the QEP and keep first-order
terms:

$$
\left(\mathbf K_0 - \omega_\ell^2\,\mathbf I\right)|u_1\rangle + i\omega_\ell\left(2\lambda_1 + \boldsymbol\Gamma\right)|v_\ell\rangle = 0 .
$$

Multiply by $\langle v_\ell|$. The first term vanishes because $\langle v_\ell|\mathbf K_0 = \omega_\ell^2\langle v_\ell|$, which leaves $2\lambda_1 + \langle v_\ell|\boldsymbol\Gamma|v_\ell\rangle = 0$:

$$
\beta_\ell \approx \tfrac12\,\langle v_\ell|\boldsymbol\Gamma|v_\ell\rangle .
$$

- It is exact for Rayleigh damping ($\langle v_\ell|a\mathbf I + b\mathbf K_0|v_\ell\rangle = a + b\,\omega_\ell^2$).
- It needs $\langle v_\ell|\boldsymbol\Gamma|v_\ell\rangle \ll \omega_\ell$ and couplings
  $\langle v_m|\boldsymbol\Gamma|v_\ell\rangle$ small compared with the gaps $|\omega_\ell - \omega_m|$; the error is second order.
  - It fails for $\omega_\ell \to 0$ at fixed damping,
  where the mode becomes overdamped.

**SoftPack note** (standard first-order perturbation of the QEP).

### 6. When ContactDamping is exactly stiffness-proportional

From the Model section, $\boldsymbol\Gamma = b\,\mathbf K_0$ holds when every contact has
$\gamma_n/k_n = \gamma_t/k_t = b$. With ratio-defined dashpots,

$$
b_n = \frac{\gamma_n}{k_n} = 2\zeta\sqrt{\frac{M_n}{k_n}},
\qquad
b_t = \frac{\gamma_t}{k_t} = 2\zeta\sqrt{\frac{M_t}{k_t}} .
$$

- **Within a contact**, $b_t = b_n$ when $k_t/k_n = M_t/M_n$, that is
  `ratio_stiffness = :matched` together with `mass_tangential = :with_rotation`.
- **Between contacts**, $b$ is the same when $M_n/k_n$ is: Hookean contacts (one $k$ for
  every pair) and equal masses.
- Without friction only $b_n$ exists, so the condition is just the second one.

Then the modes decouple (Derivation 4 with $a = 0$) and every underdamped mode decays at
exactly $b\,\omega_\ell^2/2$.

If $b_t \ne b_n \equiv b$, split $\mathbf K_0 = \mathbf K_n + \mathbf K_t$ into its normal-
and tangential-spring parts. Then $\boldsymbol\Gamma = b\,\mathbf K_0 + (b_t - b)\,\mathbf K_t$,
and Derivation 5 gives

$$
\beta_\ell \approx \frac12\left[b\,\omega_\ell^2 + (b_t - b)\,\langle v_\ell|\mathbf K_t|v_\ell\rangle\right].
$$

Both parts are positive semidefinite and add to $\mathbf K_0$, so $0 \le \langle v_\ell|\mathbf K_t|v_\ell\rangle \le \omega_\ell^2$, and $\beta_\ell$ lies between $b\,\omega_\ell^2/2$
and $b_t\,\omega_\ell^2/2$. The lowest modes still die last; exactness and decoupling are
lost. Two examples for disks, both with equal ratios $\zeta_n = \zeta_t$: with the matched
$k_t = k_n/3$ (`CundallStrack()`'s default), `mass_tangential = :pair` gives
$b_t = \sqrt3\,b$, while the default `:with_rotation` keeps $b_t = b$ at that ratio; with
$k_t = k_n$ (`Mindlin` with $\nu = 0$), `:with_rotation` gives $b_t = b/\sqrt3$.

Exactness fails, and the rate is only approximately $b\,\omega_\ell^2/2$, for:

- Hertz or Mindlin contacts: $k_n$ and $k_t$ change with each contact's overlap, so $b$
  differs between contacts.
- `Density` masses ([§4](Mass)): $M_n$ differs between pairs.
  - (For uniform disks
  $M_t = M_n/3$ for every pair, so $b_t = b_n$ still holds within each contact.)
- The stressed Hessian: the dashpots follow $\mathbf K_0$, while the true modes are those of
  $\mathbf K = \mathbf K_0 + \text{stress term}$.
  - To first order a mode of $\mathbf K$ decays
  at $(b/2)\langle v_\ell|\mathbf K_0|v_\ell\rangle$.
- Sliding contacts and clipped normal forces: the linear analysis assumes every
  contact is stuck and pushing.

**Numerical check** (**SoftPack note**). A 64-disk 2D packing (setup in
[Derivation 7](#numerical-check-of-the-frictionless-results)) with all contacts stuck,
rotations included, equal masses and $\zeta = 0.3$:

| Setting | $b_t/b$ | $\lVert\mathbf K_0\boldsymbol\Gamma - \boldsymbol\Gamma\mathbf K_0\rVert/\lVert\mathbf K_0\boldsymbol\Gamma\rVert$ | $\langle v_\ell\vert\boldsymbol\Gamma\vert v_\ell\rangle/(b\,\omega_\ell^2)$ over all modes |
|---|---|---|---|
| `:matched`, `:with_rotation` (defaults) | 1 | $8\times10^{-17}$ | 1.000 for every mode |
| `mass_tangential = :pair` | 1.732 | 0.058 | 1.21 to 1.67 |
| $k_t = k_n$, `:with_rotation` | 0.577 | 0.041 | 0.578 to 0.904 |

- With the defaults the QEP eigenvalues match each mode's quadratic to $1.4\times10^{-14}$
  (relative).
- For the other two rows the first-order formula above matches the QEP with a median
  relative error of $1.4\times10^{-6}$ and $1\times10^{-7}$ at $\zeta = 6\times10^{-4}$.
- For the stressed Hessian of the same packing ($P/k = 0.025$), $\langle v_\ell|\mathbf K_0|v_\ell\rangle/\omega_\ell^2$ ranges from 1.005 to 5.1, the largest value for the lowest
  mode; for a packing closer to jamming ($P/k = 1.9\times10^{-3}$) the largest is 2.7.

### 7. Frictionless contact matrices and relative-velocity damping

Per unit stiffness, the frictionless unstressed stiffness matrix and the
relative-velocity damping matrix are

$$
\mathbf K' = \sum_c \mathbf L^{(c)}\otimes\hat{\mathbf n}_c\hat{\mathbf n}_c^\top,
\qquad
\boldsymbol\Gamma' = \mathbf L\otimes\mathbf I_D,
\qquad
\mathbf L = \sum_c\mathbf L^{(c)},
$$

so that $\mathbf K_0 = k_n\mathbf K'$ and the `RelativeVelocityDamping` matrix is
$\gamma\,\boldsymbol\Gamma'$ (the force $-\gamma(\mathbf v_i - \mathbf v_j)$ at every contact).
Split each contact's identity into its normal and tangential projectors, $\mathbf I_D = \hat{\mathbf n}\hat{\mathbf n}^\top + (\mathbf I_D - \hat{\mathbf n}\hat{\mathbf n}^\top)$:

$$
\boldsymbol\Gamma' = \sum_c\mathbf L^{(c)}\otimes\hat{\mathbf n}_c\hat{\mathbf n}_c^\top + \sum_c\mathbf L^{(c)}\otimes\left(\mathbf I_D - \hat{\mathbf n}_c\hat{\mathbf n}_c^\top\right) = \mathbf K' + \mathbf K'_\perp .
$$

The split is exact. $\mathbf K'\_\perp$ is the same contact sum with the tangential
projector: a damping term with no spring behind it. In the design doc's notation,
$\boldsymbol\Gamma_\text{RV} = \gamma(\mathbf K' + \mathbf K'\_\perp) = b\,(\mathbf K_0 + \mathbf K_\perp)$ with $b = \gamma/k_n$ and $\mathbf K_\perp = k_n\mathbf K'\_\perp$.

#### Two disks, one contact

Disks 1 and 2, coordinates $(x_1, y_1, x_2, y_2)$, normal $\hat{\mathbf n} = (3/5, 4/5)$.
Then

$$
\hat{\mathbf n}\hat{\mathbf n}^\top = \frac{1}{25}\begin{pmatrix}9 & 12\\ 12 & 16\end{pmatrix}, \qquad
\mathbf I_2 - \hat{\mathbf n}\hat{\mathbf n}^\top = \frac{1}{25}\begin{pmatrix}16 & -12\\ -12 & 9\end{pmatrix}, \qquad
\mathbf L^{(c)} = \begin{pmatrix}1 & -1\\ -1 & 1\end{pmatrix},
$$

so

$$
\mathbf K' = \frac{1}{25}\begin{pmatrix}
9 & 12 & -9 & -12 \\
12 & 16 & -12 & -16 \\
-9 & -12 & 9 & 12 \\
-12 & -16 & 12 & 16
\end{pmatrix},
\qquad
\mathbf K'_\perp = \frac{1}{25}\begin{pmatrix}
16 & -12 & -16 & 12 \\
-12 & 9 & 12 & -9 \\
-16 & 12 & 16 & -12 \\
12 & -9 & -12 & 9
\end{pmatrix},
$$

$$
\mathbf K' + \mathbf K'_\perp = \begin{pmatrix}
1 & 0 & -1 & 0 \\
0 & 1 & 0 & -1 \\
-1 & 0 & 1 & 0 \\
0 & -1 & 0 & 1
\end{pmatrix} = \mathbf L^{(c)}\otimes\mathbf I_2 .
$$

The eigenvectors are the two rigid translations (eigenvalue 0 of both matrices), the
normal relative motion $(-\hat{\mathbf n}, \hat{\mathbf n})/\sqrt2$ (2 for $\mathbf K'$, 0 for
$\mathbf K'\_\perp$) and the sliding motion $(-\hat{\mathbf t}, \hat{\mathbf t})/\sqrt2$ (0 for
$\mathbf K'$, 2 for $\mathbf K'\_\perp$). With masses $m$ ($M_n = m/2$), the QEP per motion is:

| Motion | Normal-only damping $\gamma\,\mathbf K'$ | Relative-velocity damping $\gamma(\mathbf K' + \mathbf K'\_\perp)$ |
|---|---|---|
| Normal | $\lambda^2 + (\gamma/M_n)\lambda + k_n/M_n = 0$ | the same |
| Sliding | $\lambda^2 = 0$: slides freely, undamped | $\lambda^2 + (\gamma/M_n)\lambda = 0$: $\lambda = 0$ or $-\gamma/M_n$ |

Relative-velocity damping stops a free slide at the rate $\gamma/M_n$, with no restoring
force: the sliding velocity decays and the displacement stays. With $m = k_n = 1$ and
$\gamma = 0.3$ the computed eigenvalues are $-0.3 \pm 1.382i$ (normal, both forms) and
$-0.6$ (sliding, relative velocity only), as the table says. For one contact $\mathbf K'$
and $\mathbf K'\_\perp$ commute, because $\hat{\mathbf n}\hat{\mathbf n}^\top$ and $\mathbf I_2 - \hat{\mathbf n}\hat{\mathbf n}^\top$ do; with many contacts at different angles they do not.

#### Normal-only damping is exact

Normal-only damping has $\boldsymbol\Gamma' = \mathbf K'$ exactly, with the same contact
weights. Mass-weighted (equal masses) it is $\boldsymbol\Gamma = b\,\mathbf K_0$ with $b = \gamma_n/k_n$, so the two matrices share one eigenbasis, each $|v_\ell\rangle$ is an exact
eigenvector of the damped problem for any $b$, and

$$
\lambda_\ell^2 + b\,\omega_\ell^2\,\lambda_\ell + \omega_\ell^2 = 0,
\qquad
\beta_\ell = \frac{b\,\omega_\ell^2}{2}\quad\text{(every underdamped mode)} .
$$

This is `ContactDamping` and `ViscousRate` without friction.

#### Relative-velocity damping, to first order

With $\boldsymbol\Gamma = b\,(\mathbf K_0 + \mathbf K_\perp)$, Derivation 5 gives

$$
\beta_\ell \approx \frac{b}{2}\left[\omega_\ell^2 + \langle v_\ell|\mathbf K_\perp|v_\ell\rangle\right].
$$

- $\langle v_\ell|\mathbf K_\perp|v_\ell\rangle = k_n\sum_c\lvert(\mathbf I_D - \hat{\mathbf n}\_c\hat{\mathbf n}\_c^\top)(\mathbf q_j - \mathbf q_i)\rvert^2$, with $\mathbf q = \mathbf M^{-1/2}|v_\ell\rangle$ the
  mode's displacements, measures the mode's sliding at its contacts.
  - Everything beyond
  the proportional rate comes from it.
- For a mode whose contacts mostly slide, $\langle v_\ell|\mathbf K_\perp|v_\ell\rangle$ stays
  finite as $\omega_\ell \to 0$, so $\zeta_\ell$ grows like $1/\omega_\ell$.
  - Once overdamped, the
  mode creeps, with a slow root near $\omega_\ell^2/\langle v_\ell|\boldsymbol\Gamma|v_\ell\rangle$
  (the drag result of Derivation 4 with $a$ replaced by the mode's own damping, mixing
  ignored).
- A long-wavelength plane wave has relative displacements proportional to its wave
  number, so $\omega_\ell^2$ and $\langle v_\ell|\mathbf K_\perp|v_\ell\rangle$ both scale as the
  wave number squared and $\beta_\ell$ still goes as $\omega_\ell^2$.
  - In a triangular lattice
  with nearest-neighbor springs (24 × 24 sites, computed), $\langle v_\ell|\mathbf K_\perp|v_\ell\rangle/\omega_\ell^2 = 1/3$ for longitudinal and 3 for transverse waves, so
  $\beta_\ell \approx \tfrac{2}{3}b\,\omega_\ell^2$ and $2b\,\omega_\ell^2$.
- With friction, relative-velocity damping has no rotational entries, while
  $\mathbf K_0$ does (through $R_i$ in $\mathbf g_c$), so it is never proportional either.

**SoftPack note** (our derivation, the same algebra as the proportional case).

#### Numerical check of the frictionless results

**SoftPack note.** Setup: 64 bidisperse disks (32 of diameter 1, 32 of diameter 1.4),
Hookean contacts with $k = 1$, equal masses $m = 1$, a periodic square box at packing
fraction 0.88, energy minimized with FIRE to a largest net force below $10^{-13}$. No
particle has fewer than 3 contacts; there are 149 contacts, $z = 4.66$, $P/k = 0.025$. A second packing of 128 disks at packing fraction 0.845 (126 after removing
rattlers, 265 contacts, $z = 4.21$, $P/k = 1.9\times10^{-3}$) checks the trends nearer
jamming. Matrices were built as above and the QEP solved in linearized form (Python,
NumPy).

| Quantity | 64 disks | 126 disks |
|---|---|---|
| $\lVert[\mathbf K', \boldsymbol\Gamma']\rVert/\lVert\mathbf K'\boldsymbol\Gamma'\rVert$, normal-only | 0 (exact) | 0 (exact) |
| the same, relative velocity | 0.151 | 0.168 |
| normal-only at $\zeta = 0.98$: QEP vs per-mode roots (relative) | $2.6\times10^{-14}$ | $6.0\times10^{-14}$ |
| lowest mode $\omega_\ell/\omega_c$ | 0.157 | 0.046 |
| $\langle v_\ell\vert\mathbf K'\_\perp\vert v_\ell\rangle/\omega_\ell^2$, six lowest modes | 13 to 28 | 78 to 345 |
| the same, three highest modes | 0.27 to 0.34 | 0.29 to 0.41 |
| first-order $\beta_\ell$ vs QEP at $\zeta = 0.001$ ($b = 1.4\times10^{-3}\,\tau$): median, max relative error | $1.2\times10^{-5}$, $1.0\times10^{-3}$ | $1.7\times10^{-5}$, $8.1\times10^{-3}$ |
| the same at $\zeta = 0.01$ | $1.2\times10^{-3}$, 0.14 | $1.7\times10^{-3}$, 0.10 |

- The sliding share falls steadily with frequency: averaged over frequency quartiles of
  the 64-disk packing, $\langle v_\ell|\mathbf K'\_\perp|v_\ell\rangle/\omega_\ell^2 = 8.8$, 1.9, 0.92
  and 0.45 from lowest to highest.
- The first-order error falls in proportion to the damping, as it should; the largest
  errors are at near-degenerate mode pairs.
- At finite damping, in the 126-disk packing, the slowest decay rate is:

| Coefficient $\gamma$ ($b = \gamma/k$) | Normal-only | Relative velocity | Overdamped roots (relative velocity) |
|---|---|---|---|
| 0.05 | $1.07\times10^{-4}/\tau$ | $2.63\times10^{-2}/\tau$ | 0 |
| 0.25 (rate 0.5, the option defaults) | $5.37\times10^{-4}/\tau$ | $1.01\times10^{-2}/\tau$ | 30 |
| 1.00 | $2.15\times10^{-3}/\tau$ | $2.48\times10^{-3}/\tau$ | 362 |
| 1.386 ($\zeta = 0.98$ normal coefficient) | $2.98\times10^{-3}/\tau$ | $1.79\times10^{-3}/\tau$ | 438 |

  At the options' rate 0.5 the creeping sliding modes still decay about 19 times faster
  than the slowest ringing mode under normal-only damping. At near-critical
  coefficients the order reverses, because a creeping mode slows as its damping grows
  (rate $\approx\omega_\ell^2/\langle v_\ell|\boldsymbol\Gamma|v_\ell\rangle$), while a ringing mode
  speeds up ($b\,\omega_\ell^2/2$).

### 8. Spin and rolling

Which motions each form dissipates follows from which velocities it sees:
`ContactDamping` sees the contact-point speeds $v_n$ and $v_t$, `RelativeVelocityDamping`
the center difference $\mathbf v_i - \mathbf v_j$, and `StokesDrag` absolute velocities. For
two equal disks ($R = 0.5$, $\hat{\mathbf n} = \hat{\mathbf x}$), the dissipation rate of each
form was computed for each motion (friction on for `ContactDamping`):

| Motion | $v_n$ | $v_t$ | $\mathbf v_i - \mathbf v_j$ | `ContactDamping` | `RelativeVelocityDamping` | `StokesDrag` velocity | `StokesDrag` spin |
|---|---|---|---|---|---|---|---|
| $i$ spins in place | 0 | $-R_i\dot\theta_i$ | 0 | damped | not damped | not damped | damped |
| $j$ rolls on a still $i$ without slipping ($\mathbf v_j = R_j\dot\theta_j\hat{\mathbf t}$) | 0 | 0 | $\ne 0$ | not damped | damped | damped | damped |
| The pair rotates as one rigid body | 0 | 0 | $\ne 0$ | not damped | damped | damped | damped |
| $j$ slides along $\hat{\mathbf t}$ without spinning | 0 | $\ne 0$ | $\ne 0$ | damped | damped | damped | not damped |
| Both translate together | 0 | 0 | 0 | not damped | not damped | damped | not damped |
| Approach along $\hat{\mathbf n}$ | $\ne 0$ | 0 | $\ne 0$ | damped | damped | damped | not damped |

- `ContactDamping` damps spin in place (through the slip it makes) but not pure rolling;
  `RelativeVelocityDamping` does the reverse.
  - Neither contact form damps uniform drift.
- A rigid rotation of a touching pair dissipates nothing under `ContactDamping`
  ($v_n = v_t = 0$), as it should for a frame-independent dashpot;
  `RelativeVelocityDamping` damps it because the centers move relative to each other.
- Why spin drag exists: when the motion left in a frictional run is rolling, no contact
  dashpot sees it, and the `StokesDrag(rate_drag_velocity = 0, rate_drag_spin = rate)` option removes it
  without adding drag on translation.

**SoftPack note** (our analysis; the table was computed).

### 9. Clipping and the Coulomb limit

The switches act on one direction each, which is one reason SoftPack splits the
contact dashpot into normal and tangential parts:

$$
F_n = \max\left(0,\; k_n\delta - \gamma_n v_n\right),
\qquad
\left\lvert F_t^\text{el}\right\rvert \le \mu\,F_n^\text{el},
\qquad
\gamma_t \to 0\ \text{while sliding}.
$$

- `allow_attraction = false` clips only the normal force.
  - With `allow_attraction = true`, $F_n = k_n\delta - \gamma_n v_n$ may be negative while the particles separate.
- `limit_coulomb = :elastic` (default): a stuck contact ($\lvert F_t^\text{el}\rvert < \mu F_n^\text{el}$) carries $F_t = F_t^\text{el} - \gamma_tv_t$.
  - A sliding contact carries
  $\lvert F_t\rvert = \lvert F_t^\text{el}\rvert = \mu F_n^\text{el}$, with the dashpot off.
- `limit_coulomb = :total`: the total forces are limited, $\lvert F_t^\text{el} - \gamma_t v_t\rvert \le \mu F_n$, with $F_n$ the total normal force.
  - An approaching contact
  ($v_n < 0$) gets a higher friction limit, a separating one a lower limit, down to zero
  when $F_n$ is clipped.
- At rest every dashpot term is zero, so both rules leave $\lvert F_t^\text{el}\rvert \le \mu F_n^\text{el}$ in the finished packing.
  - They differ along the way, and frictional
  packings depend on the path ([§7](Algorithms-and-combinations)).
- Under `:elastic`, while a stuck contact is loaded toward its limit, the spring force
  and the dashpot force point the same way, so the total tangential force can briefly
  exceed $\mu F_n^\text{el}$ before the contact slips.
  - Only the sliding force is held at
  the limit.
  - The dashpot lags a slip by one step, because the algorithm reads the sliding flag stored at the end of the previous step ([§7](Algorithms-and-combinations#the-tangential-spring-and-the-coulomb-limit)), so the same overshoot can occur in the first step of a slip.
  - The limit uses $F_n^\text{el}$, so for a separating contact ($v_n > 0$) the sliding force $\mu F_n^\text{el}$ is larger than $\mu$ times the total normal force.

### 10. Time step with damping

**The update rule.** Take one damped oscillator, $\ddot x = -\omega^2x - 2\zeta\omega\dot x$, and the explicit rule in which the dashpot uses the velocity from half a step
before the positions:

$$
v_{n+1/2} = v_{n-1/2} + \Delta t\left(-\omega^2x_n - 2\zeta\omega\,v_{n-1/2}\right),
\qquad
x_{n+1} = x_n + \Delta t\,v_{n+1/2} .
$$

The same rule arises from velocity Verlet run as LAMMPS runs it (forces at $x_{n+1}$
computed with $v_{n+1/2}$; [LAMMPSreadrestart] on granular pair styles: "the forces they
compute depend on atom velocities, which are used at half-step values every timestep
when forces are computed"), from leapfrog, and from semi-implicit Euler with the
dashpot evaluated before the kick (FIRE's integrator, [§14](FIRE-settings)).

**Stability.** Eliminate $v$: $x_{n+1} - x_n = (x_n - x_{n-1})(1 - 2\zeta\eta) - \eta^2x_n$
with $\eta = \omega\Delta t$. With $x_n \propto \rho^n$,

$$
p(\rho) = \rho^2 + \left(\eta^2 + 2\zeta\eta - 2\right)\rho + \left(1 - 2\zeta\eta\right) = 0 .
$$

Both roots lie inside the unit circle if and only if $\lvert p(0)\rvert < 1$, $p(1) > 0$ and
$p(-1) > 0$ (the Jury conditions for a quadratic).

- $p(1) = \eta^2 > 0$ always.
- $\lvert 1 - 2\zeta\eta\rvert < 1$ needs $\eta < 1/\zeta$.
- $p(-1) = 4 - 4\zeta\eta - \eta^2 > 0$ needs $\eta < 2\left(\sqrt{1+\zeta^2} - \zeta\right)$.

Since $2(\sqrt{1+\zeta^2} - \zeta) = 2/(\sqrt{1+\zeta^2} + \zeta) < 1/\zeta$, the last condition
binds:

$$
\omega\,\Delta t \le 2\left(\sqrt{1+\zeta^2} - \zeta\right).
$$

At the limit $\rho = -1$: the instability flips sign every step. The bound depends on the
rule. Iterating each rule's amplification matrix and searching for the largest stable
$\omega\Delta t$ gives:

| $\zeta$ | Formula | Dashpot on the lagged half-step velocity (above) | Velocity Verlet, dashpot on the full-step velocity (implicit) | Semi-implicit Euler, dashpot on the new velocity (implicit) | Central difference, centered velocity |
|---|---|---|---|---|---|
| 0 | 2 | 2 | 2 | 2 | 2 |
| 0.5 | 1.236 | 1.236 | 2 | 3.236 | 2 |
| 0.98 | 0.840 | 0.840 | 2 | 4.760 | 2 |
| 1.96 | 0.481 | 0.481 | 2 | 8.321 | 2 |

So this formula holds for the lagged-velocity family (velocity Verlet as in LAMMPS,
leapfrog, explicit semi-implicit Euler): `integrator = :lagged_velocity_verlet`
([page](Lagged-velocity-Verlet)) and `integrator = :semi_implicit_euler`
([page](Semi-implicit-Euler-for-DampedDynamics)). A rule that treats the dashpot
implicitly is not limited by damping at all, or gains stability from it (the implicit
semi-implicit Euler limit is $2(\sqrt{1+\zeta^2} + \zeta)$ instead). The default
`integrator = :centered_velocity_verlet` ([page](Centered-velocity-Verlet)) is the
"velocity Verlet, dashpot on the full-step velocity" column, with the limit 2 at every
$\zeta$. Only the lagged form needs a half-step state at a restart, its last forces and
torques ([§6](A-packing-that-does-not-converge)). **SoftPack note** (our derivation and check).

**One contact.** With $t_\text{col} = \pi/\omega_c$ ([§12](Time-step)) and $\zeta = 0.98$, the
lagged form and the semi-implicit Euler need $\omega_c\Delta t \le 0.8403$, so
$\Delta t \le 0.8403\,t_\text{col}/\pi = 0.2675\,t_\text{col}$, 13.4 times the default step
$t_\text{col}/50$. The default centered form needs only $\omega_c\Delta t \le 2$, so
$\Delta t \le 2\,t_\text{col}/\pi = 0.6366\,t_\text{col}$, 31.8 times the default step.

**A packing.** With $\boldsymbol\Gamma = b\,\mathbf K_0$ each mode is its own oscillator with
$\zeta_\ell = \zeta\omega_\ell/\omega_c$ (Derivation 4), so for the lagged form and the Euler each
needs $\omega_\ell\Delta t \le 2(\sqrt{1+\zeta_\ell^2} - \zeta_\ell)$, and for the centered
form each needs only $\omega_\ell\Delta t \le 2$. The left side grows and the right side shrinks with
$\omega_\ell$, so the fastest mode sets the step. How fast can it be? For equal masses and
Hookean contacts, mass-weighted,

$$
\langle u|\mathbf K_0|u\rangle = \sum_c \frac{k_n}{m}\left[\hat{\mathbf n}\cdot(\mathbf u_j - \mathbf u_i)\right]^2
\le \frac{2k_n}{m}\sum_c\left(\lvert\mathbf u_i\rvert^2 + \lvert\mathbf u_j\rvert^2\right)
= \omega_c^2\sum_i z_i\lvert\mathbf u_i\rvert^2 \le z_\text{max}\,\omega_c^2\,\langle u|u\rangle,
$$

so $\omega_\text{max} \le \sqrt{z_\text{max}}\,\omega_c$, with $z_\text{max}$ the largest number of
contacts on one particle. The same bound holds with friction at matched stiffness: each
contact adds $\omega_c^2[(\hat{\mathbf h}\cdot\mathbf u)^2 + (\hat{\mathbf g}\cdot\mathbf u)^2]$ with
orthogonal unit vectors $\hat{\mathbf h}$, $\hat{\mathbf g}$ supported on the two particles.
The design doc's estimate puts the mean contact number in place of $z_\text{max}$:

| Case | $\omega_\text{max}/\omega_c$ | $\zeta$ of the fastest mode | Stable $\Delta t$, lagged and Euler | Margin over $t_\text{col}/50$ | Stable $\Delta t$, centered | Margin over $t_\text{col}/50$ |
|---|---|---|---|---|---|---|
| One contact | 1 | 0.98 | $0.2675\,t_\text{col}$ | 13.4 | $0.6366\,t_\text{col}$ | 31.8 |
| Design-doc estimate, 2D, $z = 4$ | 2 | 1.96 | $0.0765\,t_\text{col}$ | 3.8 | $0.3183\,t_\text{col}$ | 15.9 |
| Design-doc estimate, 3D, $z = 6$ | 2.449 | 2.40 | $0.0520\,t_\text{col}$ | 2.6 | $0.2599\,t_\text{col}$ | 13.0 |
| Bound with $z_\text{max} = 6$ (2D test packings) | 2.449 | 2.40 | $0.0520\,t_\text{col}$ | 2.6 | $0.2599\,t_\text{col}$ | 13.0 |
| Bound with $z_\text{max} = 12$ (3D test packing) | 3.464 | 3.39 | $0.0265\,t_\text{col}$ | 1.3 | $0.1838\,t_\text{col}$ | 9.2 |
| Measured, 64 disks, frictionless | 1.667 | 1.63 | $0.108\,t_\text{col}$ | 5.4 | $0.3819\,t_\text{col}$ | 19.1 |
| Measured, 64 disks, friction, rotations | 1.852 | 1.82 | $0.088\,t_\text{col}$ | 4.4 | $0.3438\,t_\text{col}$ | 17.2 |
| Measured, 127 spheres ($z = 7.6$), frictionless | 1.844 | 1.81 | $0.089\,t_\text{col}$ | 4.5 | $0.3452\,t_\text{col}$ | 17.3 |
| Measured, 127 spheres, friction ($k_t = \tfrac27k_n$), rotations | 2.102 | 2.06 | $0.070\,t_\text{col}$ | 3.5 | $0.3029\,t_\text{col}$ | 15.1 |

- For the measured 2D networks the stable step was also found by iterating the full
  linear update of the damped network; it matches the per-mode formula at
  $\omega_\text{max}$ to four digits.
- The centered columns are $2/\omega_\text{max}$, exact for `ContactDamping` with its defaults because the modes decouple, and a test on random networks supports it for non-proportional damping ([Integrator tests](Algorithms-and-combinations#integrator-tests)). **SoftPack note.**
- The doc's 0.08 and 0.05 $t_\text{col}$ are estimates, not bounds: the strict bound uses
  $z_\text{max}$.
  - The measured packings are more stable than the estimates.
- The 3D packing is 128 bidisperse spheres (diameters 1 and 1.4) at packing fraction
  0.68, made like the 2D ones, with 127 left after removing particles with fewer than 4
  contacts.
  - **SoftPack note** for every row except the doc's two estimates.

## Defaults and their reasons

### Normal and Tangential Contact Damping

```julia
pack(                                                    # run the packing with all contact damping defaults
    algorithm = DampedDynamics(                          # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(                  # one dashpot per contact in each direction
            ratio_damping_normal     = 0.98,             # normal dashpot at 98% of its critical value
            ratio_damping_tangential = 0.98,             # tangential dashpot at 98% of its critical value
            mass_tangential          = :with_rotation,   # tangential critical value uses the sliding mass
            allow_attraction         = false,            # dashpot never makes a contact pull
            limit_coulomb            = :elastic,         # friction limit applies to elastic spring forces only
        )                                                # end of ContactDamping call
    )                                                    # end of DampedDynamics call
)                                                        # end of pack call
```

- `pack(...)` — runs the packing; particles are compressed and relaxed until a force-balanced configuration is found.

- `algorithm = DampedDynamics(...)` — integrate Newton's law with a dashpot at every contact, so each particle obeys

$$M\ddot{\mathbf{q}} + \Gamma\dot{\mathbf{q}} + K\mathbf{q} = 0$$

where $\Gamma$ is built from the contact dashpots chosen below.

- `damping_model = ContactDamping(...)` — place one dashpot per contact in each active direction (normal always; tangential when friction is on).

- `ratio_damping_normal = 0.98` — set the normal dashpot to 98% of the contact's critical value,

$$\gamma_n = \zeta_n \cdot 2\sqrt{k_n M_n}, \qquad \frac{1}{M_n} = \frac{1}{m_i} + \frac{1}{m_j}$$

Using a ratio rather than a raw coefficient gives the same $\zeta_n$ for Hooke and Hertz contacts alike. [Agnolin2007] "The present study being focussed on statics, we generally use a strong dissipation, ζ = 0.98, to approach equilibrium faster."

- `ratio_damping_tangential = 0.98` — set the tangential dashpot to 98% of the tangential critical value,

$$\gamma_t = \zeta_t \cdot 2\sqrt{k_t M_t}$$

Matching $\zeta_t = \zeta_n$ ensures $\Gamma = b K_0$ (stiffness-proportional damping), so every mode decays independently at rate $\beta_\ell = b\,\omega_\ell^2/2$. [Somfai2005] damp both directions at the same fraction of critical.

- `mass_tangential = :with_rotation` — compute $M_t$ using the full sliding mass including particle spin,

$$\frac{1}{M_t} = \frac{1}{m_i} + \frac{1}{m_j} + \frac{R_i^2}{I_i} + \frac{R_j^2}{I_j}$$

A tangential impulse spins both particles, so slip responds like $M_t < M_n$ ($m/6$ for equal disks). Using $M_n$ instead would make $\zeta_t = \sqrt{3}\,\zeta_n = 1.70$ for disks — overdamped.

- `allow_attraction = false` — clip the normal force so the dashpot cannot pull,

$$F_n = \max\!\left(0,\; F_n^\text{el} - \gamma_n v_n\right)$$

[Somfai2005] "We impose that the total radial force, which now also contains the viscous contribution, never becomes attractive." Without this clip, $\zeta = 0.98$ gives restitution $e \approx 2\times10^{-7}$; with the clip, $e = 0.139$.

- `limit_coulomb = :elastic` — apply the Coulomb friction limit to elastic forces only,

$$\left|F_t^\text{el}\right| \le \mu F_n^\text{el}$$

A sliding contact carries exactly $\mu F_n^\text{el}$ with the tangential dashpot switched off. [Agnolin2007] "We do not introduce any tangential viscous force, and impose the Coulomb inequality to elastic force components only."

---

### Normal ratio 0.98

```julia
pack(                                      # run the packing with the normal ratio
    algorithm = DampedDynamics(            # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(    # one dashpot per contact, normal direction
            ratio_damping_normal = 0.98,   # normal dashpot at 98% of its critical value (default)
        )                                  # end of ContactDamping call
    )                                      # end of DampedDynamics call
)                                          # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots; see [`ContactDamping(ratio_damping_normal = …)`](Damping#contactdampingratio_damping_normal--) for the full parameter list.
- `ratio_damping_normal = 0.98` **(default)** — set the normal dashpot to 98% of the contact's critical value,

$$\gamma_n = \zeta_n \cdot 2\sqrt{k_n M_n}, \qquad \frac{1}{M_n} = \frac{1}{m_i} + \frac{1}{m_j}$$

Using a ratio rather than a raw coefficient gives the same $\zeta_n$ for Hooke and Hertz contacts alike. [Gilabert2007] "We choose its value as a constant fraction ζ of the critical damping coefficient." [Agnolin2007] "The present study being focussed on statics, we generally use a strong dissipation, ζ = 0.98, to approach equilibrium faster." and "This particular value is admittedly rather arbitrary: the initial motivation for choosing ζ < 1 is the computational inefficiency of overdamped contacts with ζ > 1 in the case of linear contact elasticity." Packing is insensitive: "changes of ζ in the range between 0.7 and 1 have virtually no detectable effect." With `allow_attraction = false`, $\zeta = 0.98$ gives restitution $e = 0.139$ (Derivation 1); collective modes below $1.02\,\omega_c$ stay underdamped at $\zeta_\ell = 0.98\,\omega_\ell/\omega_c$ (Derivation 4).

---

### Tangential ratio 0.98

```julia
pack(                                          # run the packing with the tangential ratio
    algorithm = DampedDynamics(                # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(        # contact dashpot, tangential direction
            ratio_damping_tangential = 0.98,   # tangential dashpot at 98% of its critical value (default)
        )                                      # end of ContactDamping call
    )                                          # end of DampedDynamics call
)                                              # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `ratio_damping_tangential = 0.98` **(default)** — set the tangential dashpot to 98% of its critical value,

$$\gamma_t = \zeta_t \cdot 2\sqrt{k_t M_t}$$

Applies when friction is on. With `ratio_stiffness = :matched` ([§13](Friction-models)) and `mass_tangential = :with_rotation`, using the same ratio $\zeta_t = \zeta_n$ gives $b = 2\zeta/\omega_c$ in both directions, so $\boldsymbol\Gamma = b\,\mathbf K_0$ and every underdamped mode decays at exactly $b\,\omega_\ell^2/2$ (Derivations 4 and 6). One raw coefficient in both directions would give $\zeta_t = 3\zeta_n$ for disks — overdamped — and mixed modes. [Somfai2005] "which is at every instant a given constant fraction of the linear critical viscous damping, both for the normal and for the tangential force." [Silbert2001] "Making γt/γn non-zero quickens the approach to the steady state by draining out more energy."

---

### Tangential critical value on the sliding mass

```julia
pack(                                           # run the packing with the sliding-mass critical value
    algorithm = DampedDynamics(                 # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(         # contact dashpots
            mass_tangential = :with_rotation,   # tangential critical value uses the sliding mass (default)
        )                                       # end of ContactDamping call
    )                                           # end of DampedDynamics call
)                                               # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `mass_tangential = :with_rotation` **(default)** — compute $M_t$ using the full sliding mass including particle spin,

$$\frac{1}{M_t} = \frac{1}{m_i} + \frac{1}{m_j} + \frac{R_i^2}{I_i} + \frac{R_j^2}{I_j}$$

A tangential impulse at the contact pushes and spins both particles, so slip responds like $M_t < M_n$ ($m/6$ for equal disks, $m/7$ for spheres; Derivation 2). One ratio $\zeta$ then gives one physical damping ratio in each direction. Alternative `:pair` uses only $M_n$; for equal disks $0.98$ becomes $0.98\sqrt{3} = 1.70$ — overdamped (Derivation 3). With matched stiffness, $\gamma_t/\gamma_n = 1/3$ for disks. **SoftPack choice**, from rigid-body mechanics of two particles.

---

### Dashpots never pull

```julia
pack(                                     # run the packing with the dashpot unable to pull
    algorithm = DampedDynamics(           # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(   # contact dashpots
            allow_attraction = false,     # normal force clipped so the dashpot never pulls (default)
        )                                 # end of ContactDamping call
    )                                     # end of DampedDynamics call
)                                         # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `allow_attraction = false` **(default)** — clip the normal force so the dashpot cannot pull,

$$F_n = \max\!\left(0,\; F_n^\text{el} - \gamma_n v_n\right)$$

When separating particles have a large dashpot force it can outweigh the spring and produce a tensile force. [Somfai2005] "We impose that the total radial force, which now also contains the viscous contribution, never becomes attractive." [LAMMPSgran] offer the same switch via `limit_damping`. SoftPack's particles are cohesionless; a pulling dashpot is an artifact. The clip changes restitution: at $\zeta = 0.98$, $e = 0.139$ instead of $2\times10^{-7}$ (Derivation 1).

---

### Friction limit on spring forces

```julia
pack(                                     # run the packing with the elastic friction limit
    algorithm = DampedDynamics(           # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(   # contact dashpots
            limit_coulomb = :elastic,     # friction limit applies to elastic forces only (default)
        )                                 # end of ContactDamping call
    )                                     # end of DampedDynamics call
)                                         # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `limit_coulomb = :elastic` **(default)** — apply the Coulomb limit to elastic tangential forces only,

$$\left|F_t^\text{el}\right| \le \mu F_n^\text{el}$$

A sliding contact carries exactly $\mu F_n^\text{el}$ with its tangential dashpot switched off. [Agnolin2007] "We do not introduce any tangential viscous force, and impose the Coulomb inequality to elastic force components only." At rest every dashpot is zero, so the finished packing's forces are purely elastic and satisfy the Coulomb limit exactly. Switching the dashpot off while sliding is a **SoftPack choice**: slip already removes energy and it keeps the sliding force at the Coulomb limit.

---

### No Stokes drag

```julia
pack(                             # run the packing with no Stokes drag
    algorithm = DampedDynamics(   # damped dynamics instead of the default FIRE
        drag_model = nothing,     # no Stokes drag on particle velocities or spins (default)
    )                             # end of DampedDynamics call
)                                 # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `drag_model = nothing` **(default)** — no Stokes drag on particle velocities or spins. **SoftPack choice.**

Contact damping acts on relative motion only: it adds no drag on uniform drift, no extra time scale, and does not make low-frequency modes creep (Derivation 4). The cost is slower settling of particles with few contacts and of pure rolling (Derivation 8). [Shimada2026] add drag because "Without these single-particle dissipative interactions, dissipation occurs only when particles are in contact with each other. As a result, particles with fewer contacts dissipate energy more slowly."

---

### FIRE: no damping

```julia
pack(                              # run the packing with FIRE and no damping
    algorithm = FIRE(              # FIRE minimization, the default algorithm
        damping_model = nothing,   # no contact dashpots (default)
        drag_model    = nothing,   # no Stokes drag (default)
    )                              # end of FIRE call
)                                  # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings); steers velocities toward the net force and zeroes them when motion turns uphill.
- `damping_model = nothing` **(default)** — no contact dashpots added.
  - FIRE removes energy through its own velocity-rescaling rules; dashpots are unnecessary.
  - [Guenole2020] "Since the velocities are reset to zero at the beginning of the pseudo-dynamic run and also periodically during the run in FIRE 2.0, it turns out that both integrators are almost identical, as also confirmed by preliminary simulations."
- `drag_model = nothing` **(default)** — no Stokes drag.
  - Both keywords accept the same values as `DampedDynamics` if added.


## Options

Every option is a setting of `pack()` and combines with any algorithm, contact law, and friction model ([§7](Algorithms-and-combinations)).

---

### Moderate contact damping (restitution 0.57)

```julia
pack(                                         # run the packing with moderate contact damping
    algorithm = DampedDynamics(               # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(       # one dashpot per contact in each direction
            ratio_damping_normal     = 0.2,   # normal dashpot at 0.2 of its critical value
            ratio_damping_tangential = 0.2,   # tangential dashpot at 0.2 of its critical value
        )                                     # end of ContactDamping call
    )                                         # end of DampedDynamics call
)                                             # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `ratio_damping_normal = 0.2`, `ratio_damping_tangential = 0.2` — $\zeta = 0.2$ gives restitution $e = 0.57$ with the default `allow_attraction = false` (Derivation 1).
  - The design doc converts [Santos2024]'s `ViscousRate` defaults ($r = 0.5$) to $\zeta = 0.177$ for equal-mass Hookean contacts, the same strength to within the rounding of 0.2; that value gives $e = 0.61$.

---

### Normal damping only (tangential damping off)

```julia
pack(                                          # run the packing with tangential damping off
    algorithm = DampedDynamics(                # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(        # contact dashpots, normal direction only
            ratio_damping_normal     = 0.98,   # normal dashpot at 98% of its critical value
            ratio_damping_tangential = 0,      # tangential = 0: no tangential dashpot
        )                                      # end of ContactDamping call
    )                                          # end of DampedDynamics call
)                                              # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `ratio_damping_normal = 0.98` — the normal dashpot at its default ratio ([`ContactDamping(ratio_damping_normal = …)`](#contactdampingratio_damping_normal--)).
- `ratio_damping_tangential = 0` — disable the tangential dashpot; the normal dashpot remains.
  - LAMMPS's `dampflag = 0` switch: [LAMMPSgran] "dampflag = 0 or 1 if tangential damping force is excluded or included."
  - With friction, $b_t = 0$; by [Derivation 6](#6-when-contactdamping-is-exactly-stiffness-proportional) each mode decays at about $\tfrac{b}{2}(\omega_\ell^2 - \langle v_\ell|\mathbf K_t|v_\ell\rangle)$: modes that load mostly tangential springs are barely damped.
  - [Agnolin2007]'s setting: "We do not introduce any tangential viscous force."

---

### Tangential ratio on the pair mass

```julia
pack(                                           # run the packing with the pair-mass tangential ratio
    algorithm = DampedDynamics(                 # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(         # contact dashpots, normal and tangential
            ratio_damping_tangential = 0.98,    # tangential dashpot at 98% of its critical value
            mass_tangential          = :pair,   # tangential critical value uses the pair mass
        )                                       # end of ContactDamping call
    )                                           # end of DampedDynamics call
)                                               # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `ratio_damping_tangential = 0.98` — the tangential dashpot at its default ratio ([`ContactDamping(ratio_damping_tangential = …)`](#contactdampingratio_damping_tangential--)).
- `mass_tangential = :pair` — compute $\gamma_{t,\text{crit}} = 2\sqrt{k_t M_n}$ using the translational pair mass $M_n$ instead of the sliding mass $M_t$.
  - For equal disks $0.98$ becomes $0.98\sqrt{3} = 1.70$ — overdamped — and breaks exact stiffness-proportionality ([Derivation 3](#3-critical-values-in-the-two-directions)).
  - This is the conventional raw-coefficient approach.

---

### No contact damping

```julia
pack(                              # run the packing with no contact dashpots
    algorithm = DampedDynamics(    # damped dynamics instead of the default FIRE
        damping_model = nothing,   # remove all contact dashpots
    )                              # end of DampedDynamics call
)                                  # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = nothing` — remove all contact dashpots.
  - With the default `drag_model = nothing`, nothing removes energy, so pair it with a drag setting ([`DampedDynamics(drag_model = …)`](#dampeddynamicsdrag_model--)).
  - `FIRE(damping_model = nothing)` is FIRE's own default, where FIRE's velocity rules remove the energy ([FIRE: no damping](#fire-no-damping)).

---

### Dashpot allowed to pull

```julia
pack(                                     # run the packing with a pulling dashpot allowed
    algorithm = DampedDynamics(           # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(   # contact dashpots, normal and tangential
            allow_attraction = true,      # normal dashpot may produce a tensile force
        )                                 # end of ContactDamping call
    )                                     # end of DampedDynamics call
)                                         # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `allow_attraction = true` — allow the normal dashpot to produce a tensile force, $F_n = F_n^\text{el} - \gamma_n v_n$, which may be negative when particles separate.
  - This is LAMMPS behavior without `limit_damping` [LAMMPSgran].
  - At $\zeta = 0.98$, restitution becomes $e = \exp(-\pi\zeta/\sqrt{1-\zeta^2}) \approx 2\times10^{-7}$ ([Derivation 1](#1-one-contact-critical-damping-damping-ratio-restitution)).

---

### ViscousRate

```julia
pack(                                        # run the packing with fixed-rate dashpots
    algorithm = DampedDynamics(              # damped dynamics instead of the default FIRE
        damping_model = ViscousRate(         # fixed-coefficient dashpots on the pair mass
            rate_damping_normal     = 0.5,   # normal dashpot rate, in units of 1/tau
            rate_damping_tangential = 0.5,   # tangential dashpot rate, in units of 1/tau
        )                                    # end of ViscousRate call
    )                                        # end of DampedDynamics call
)                                            # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ViscousRate(...)` — fixed-coefficient dashpots: $\gamma = M_n r$ in each direction (pair mass, as LAMMPS does).
- `rate_damping_normal = 0.5`, `rate_damping_tangential = 0.5` — rates $r_n = r_t = 0.5$ in units of $1/\tau$, $\tau = \sqrt{m_\text{ref}/k}$.
  - These are [Santos2024]'s values.

For equal masses ($M_n = m/2$): $\zeta_n = 0.177$, restitution 0.606 with `allow_attraction = false`. With $k_t = k_n$ and equal rates (Santos's setup) the damping is exactly stiffness-proportional. Takes the same `allow_attraction` and `limit_coulomb` keywords.

---

### RelativeVelocityDamping

```julia
pack(                                              # run the packing with relative-velocity damping
    algorithm = DampedDynamics(                    # damped dynamics instead of the default FIRE
        damping_model = RelativeVelocityDamping(   # one dashpot on the full relative velocity
            rate_damping = 0.5,                    # dashpot rate, in units of 1/tau
        )                                          # end of RelativeVelocityDamping call
    )                                              # end of DampedDynamics call
)                                                  # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = RelativeVelocityDamping(...)` — one dashpot on the full relative velocity of two centers (no spin, no torque),

$$\mathbf{F}_{ij} = -\gamma(\mathbf{v}_i - \mathbf{v}_j), \qquad \gamma = M_n r$$

- `rate_damping = 0.5` — rate $r = 0.5$ in units of $1/\tau$.

The CD model of [Vagberg2014]. Never stiffness-proportional; sliding low-frequency modes creep near jamming (Derivation 7). Use to match a later simulation that also damps the full relative velocity. Takes the same `allow_attraction` and `limit_coulomb` keywords.

---

### Friction limit on total forces

```julia
pack(                                     # run the packing with the total-force friction limit
    algorithm = DampedDynamics(           # damped dynamics instead of the default FIRE
        damping_model = ContactDamping(   # contact dashpots, normal and tangential
            limit_coulomb = :total,       # friction limit on total forces, as in LAMMPS
        )                                 # end of ContactDamping call
    )                                     # end of DampedDynamics call
)                                         # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `damping_model = ContactDamping(...)` — contact dashpots.
- `limit_coulomb = :total` — cap the total tangential force at $\mu$ times the total normal force,

$$\left|F_t\right| \le \mu F_n$$

LAMMPS behavior: [LAMMPSgran] "the Coulomb criterion Ft = xmu*Fn, where Ft and Fn are the total tangential and normal force components." An approaching contact gets a higher friction limit; a separating one gets lower, down to zero when $F_n$ is clipped. See Derivation 9 for path-dependence implications.

---

### StokesDrag — always on

```julia
pack(                                       # run the packing with Stokes drag on every particle
    algorithm = DampedDynamics(             # damped dynamics instead of the default FIRE
        drag_model = StokesDrag(            # global Stokes drag on velocity and spin
            rate_drag_velocity = rate,      # drag rate on velocity; required, no default
            rate_drag_spin     = rate,      # drag rate on spin; defaults to the velocity rate
            active_during      = :always,   # drag on for the whole run
        )                                   # end of StokesDrag call
    )                                       # end of DampedDynamics call
)                                           # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `drag_model = StokesDrag(...)` — global Stokes drag: force $\mathbf{F} = -a_v m \mathbf{v}$ and torque $\mathbf{T} = -a_s I \boldsymbol\omega$ (the mass-proportional $a\mathbf{M}$ Rayleigh term, Derivation 4).
- `rate_drag_velocity = rate` — **required; no default.**
  - The right size depends on the packing's soft-mode frequencies (which change with pressure and system size).
  - [Xiong2019] chose theirs "so that the dynamics are in the overdamped limit."
  - Modes with $\omega_\ell < a/2$ are overdamped and relax at $\sim\omega_\ell^2/a$.
- `rate_drag_spin = rate` — torque rate; defaults to `rate_drag_velocity` so translation and rotation decay at the same rate ($\Gamma = aM$).
  - Set separately as [Shimada2026] do.
- `active_during = :always` — drag on for the whole run [Shimada2026, Xiong2019].

---

### StokesDrag — compression only

```julia
pack(                                            # run the packing with drag only while compressing
    algorithm = DampedDynamics(                  # damped dynamics instead of the default FIRE
        drag_model = StokesDrag(                 # global Stokes drag
            rate_drag_velocity = rate,           # drag rate on velocity; required, no default
            active_during      = :compression,   # drag on until the target pressure is reached
        )                                        # end of StokesDrag call
    )                                            # end of DampedDynamics call
)                                                # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `drag_model = StokesDrag(...)` — global Stokes drag.
- `rate_drag_velocity = rate` — the drag rate on velocity, required with no default ([`StokesDrag(rate_drag_velocity, rate_drag_spin, active_during)`](#stokesdragrate_drag_velocity-rate_drag_spin-active_during)).
- `active_during = :compression` — drag on, for velocity and spin together, in every minimization of the compression protocol until the pressure is first within `tolerance_pressure` of the target, then switched off ([§2](Default-packing#isotropic-compression)).
  - [Somfai2007] "The packings are constructed by cooling while slowly inflating the particle radii in the presence of a linear damping force" and "Once a packing is made, the additional damping force is switched off."
  - Where to switch it off during preparation is a **SoftPack choice**.

---

### Spin drag only

```julia
pack(                                    # run the packing with spin drag only
    algorithm = DampedDynamics(          # damped dynamics instead of the default FIRE
        drag_model = StokesDrag(         # global Stokes drag with zero velocity component
            rate_drag_velocity = 0,      # no drag on translation
            rate_drag_spin     = rate,   # drag rate on particle spin
        )                                # end of StokesDrag call
    )                                    # end of DampedDynamics call
)                                        # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations).
- `drag_model = StokesDrag(...)` — global Stokes drag with zero velocity component.
- `rate_drag_velocity = 0`, `rate_drag_spin = rate` — add drag only on particle spin, leaving translation undamped.
  - Contact dashpots do not damp pure rolling ($v_t = 0$ when a particle rolls without slipping; [Derivation 8](#8-spin-and-rolling)).
  - Runs with friction that stall on rolling motion can add a small spin drag without introducing velocity drag on the whole packing.

`ViscousRate`, `RelativeVelocityDamping` and `StokesDrag` take the same `allow_attraction` and `limit_coulomb` keywords as `ContactDamping`.


## Worked numbers

Units: $m = k = 1$, equal disks, Hookean contacts, so $\tau = 1$, $M_n = 1/2$, $M_t = 1/6$,
and with matched friction $k_t = 1/3$. All values computed (Python).

| Quantity | Value |
|---|---|
| Contact frequency $\omega_c = \sqrt{k_n/M_n}$ | $1.414/\tau$ |
| Collision time $t_\text{col} = \pi/\omega_c$; default step $t_\text{col}/50$ | $2.221\,\tau$; $0.0444\,\tau$ |
| $\gamma_n$ at $\zeta = 0.98$ | $1.386\sqrt{km}$ |
| $\gamma_t$ at $\zeta = 0.98$ (matched, `:with_rotation`) | $0.462\sqrt{km}$ ($\gamma_t/\gamma_n = 1/3$) |
| $b = \gamma_n/k_n = \gamma_t/k_t = 2\zeta/\omega_c$ | $1.386\,\tau$ |
| Modes overdamped under the defaults | $\omega_\ell > 1.02\,\omega_c$: 66 of 126 (64 disks), 119 of 250 (126 disks) |
| Restitution at $\zeta = 0.98$: pulling dashpot / default clip | $1.9\times10^{-7}$ / 0.139 |
| `ViscousRate` defaults: $\gamma$, $\zeta_n$, $\zeta_t$ (disks, matched) | 0.25, 0.177, 0.530 |
| Ratio measured on the pair mass, 0.98 means | 1.70 (disks), 1.83 (spheres) |
| Slowest mode, 64 disks ($P/k = 0.025$), defaults without friction | $\omega_\ell = 0.157\,\omega_c$, $\zeta_\ell = 0.154$, $\beta_\ell = 0.034/\tau$, $e$-folding in 658 steps |
| Slowest mode, 126 disks ($P/k = 1.9\times10^{-3}$) | $\omega_\ell = 0.046\,\omega_c$, $\zeta_\ell = 0.045$, $\beta_\ell = 3.0\times10^{-3}/\tau$, $e$-folding in 7565 steps; a factor $10^{-8}$ in $1.4\times10^5$ steps |
| Stable step at $\zeta = 0.98$: one contact / doc estimate 2D / doc estimate 3D | $0.27$ / $0.077$ / $0.052\,t_\text{col}$ |

The last two "slowest mode" rows show why the stopping rule is reached last by the
lowest modes: near jamming they ring for thousands of steps even at near-critical
contact damping. **SoftPack note.**

## Open questions

- The time-step margins are, in the design doc's words, "estimates, to be checked once `DampedDynamics` runs".
  - The bound $\omega\,\Delta t \le 2$ of the default centered integrator was tested only on linear networks, and the damping penalty applies to the lagged and Euler options ([Derivation 10](#10-time-step-with-damping)).
- `StokesDrag(velocity)` has no default; no source gives a value.
- Where `active_during = :compression` switches the drag off is a SoftPack choice with no
  source.
- How large the departures from exact proportionality are in practice (Hertz, Mindlin,
  `Density` masses, stressed Hessian) has been estimated only on small test packings
  (Derivation 6); it has not been measured in production runs.

## Related pages

- [§4 Mass](Mass): `EqualMass` and `Density`, which decide whether $b$ is the same
  at every contact.
- [§5 Convergence criterion](Convergence-criterion): the force test that the slowest
  modes must pass.
- [§6 A packing that does not converge](A-packing-that-does-not-converge): the lagged
  velocity Verlet stores its half-step state in a restart because dashpots depend on velocity.
- [§7 Algorithms and combinations](Algorithms-and-combinations): `DampedDynamics` and
  FIRE; damping as part of the protocol; the `integrator` setting.
- [Centered velocity Verlet](Centered-velocity-Verlet), [Lagged velocity Verlet](Lagged-velocity-Verlet),
  [Semi-implicit Euler](Semi-implicit-Euler-for-DampedDynamics): the three integrators, each with its stable step.
- [§12 Time step](Time-step): $t_\text{col}$ and the default step.
- [§13 Friction models](Friction-models): `ratio_stiffness = :matched` and the
  Coulomb coefficient.
- [§14 FIRE settings](FIRE-settings): FIRE's integrator and its own energy removal.
- [Notation](Notation), [References](References), [Wiki index](Home).

## References

- **[Agnolin2007]** Ivana Agnolin, Jean-Noël Roux (2007). *Internal states of model isotropic granular packings. I. Assembling process, geometry, and contact networks*. Physical Review E **76**, 061302. [doi:10.1103/physreve.76.061302](https://doi.org/10.1103/physreve.76.061302).
- **[Gilabert2007]** F. A. Gilabert, J.-N. Roux, A. Castellanos (2007). *Computer simulation of model cohesive powders: Influence of assembling procedure and contact laws on low consolidation states*. Physical Review E **75**, 011303. [doi:10.1103/physreve.75.011303](https://doi.org/10.1103/physreve.75.011303).
- **[Guenole2020]** Julien Guénolé, Wolfram G. Nöhring, Aviral Vaid, Frédéric Houllé, Zhuocheng Xie, Aruna Prakash, Erik Bitzek (2020). *Assessment and optimization of the fast inertial relaxation engine (fire) for energy minimization in atomistic simulations and its implementation in lammps*. Computational Materials Science **175**, 109584. [doi:10.1016/j.commatsci.2020.109584](https://doi.org/10.1016/j.commatsci.2020.109584).
- **[LAMMPSgran]** LAMMPS developers. *LAMMPS documentation: pair_style gran/hooke, gran/hooke/history, gran/hertz/history*. <https://docs.lammps.org/pair_gran.html>. Accessed 2026-11-18.
- **[LAMMPSreadrestart]** LAMMPS developers. *LAMMPS documentation: read_restart command*. <https://docs.lammps.org/read_restart.html>. Accessed 2026-11-19.
- **[Santos2024]** A. P. Santos, Ishan Srivastava, Leonardo E. Silbert, Jeremy B. Lechman, Gary S. Grest (2024). *Protocol-dependent frictional granular jamming simulations: cyclical, compression, and expansion*. Frontiers in Soft Matter **3**, 1326756. [doi:10.3389/frsfm.2023.1326756](https://doi.org/10.3389/frsfm.2023.1326756).
- **[Schwager2007]** Thomas Schwager, Thorsten Pöschel (2007). *Coefficient of restitution and linear–dashpot model revisited*. Granular Matter **9**, 465–469. [doi:10.1007/s10035-007-0065-z](https://doi.org/10.1007/s10035-007-0065-z). arXiv:cond-mat/0701278.
- **[Shimada2026]** Masanari Shimada, Yusuke Hara, Shihori Koyama, Ryohei Seto, Maria Yokota (2026). *Linear stability and viscoelastic response in weakly jammed frictional granular systems*. arXiv:2608.30151. <https://arxiv.org/abs/2608.30151>.
- **[Silbert2001]** Leonardo E. Silbert, Deniz Ertaş, Gary S. Grest, Thomas C. Halsey, Dov Levine, Steven J. Plimpton (2001). *Granular flow down an inclined plane: Bagnold scaling and rheology*. Physical Review E **64**, 051302. [doi:10.1103/physreve.64.051302](https://doi.org/10.1103/physreve.64.051302).
- **[Somfai2005]** Ellák Somfai, Jean-Noël Roux, Jacco H. Snoeijer, Martin van Hecke, Wim van Saarloos (2005). *Elastic wave propagation in confined granular systems*. Physical Review E **72**, 021301. [doi:10.1103/physreve.72.021301](https://doi.org/10.1103/physreve.72.021301).
- **[Somfai2007]** Ellák Somfai, Martin van Hecke, Wouter G. Ellenbroek, Kostya Shundyak, Wim van Saarloos (2007). *Critical and noncritical jamming of frictional grains*. Physical Review E **75**, 020301. [doi:10.1103/physreve.75.020301](https://doi.org/10.1103/physreve.75.020301).
- **[Vagberg2014]** Daniel Vågberg, Peter Olsson, S. Teitel (2014). *Dissipation and Rheology of Sheared Soft-Core Frictionless Disks Below Jamming*. Physical Review Letters **112**, 208303. [doi:10.1103/PhysRevLett.112.208303](https://doi.org/10.1103/PhysRevLett.112.208303). arXiv:1311.4902.
- **[Xiong2019]** Fansheng Xiong, Philip Wang, Abram H. Clark, Thibault Bertrand, Nicholas T. Ouellette, Mark D. Shattuck, Corey S. O’Hern (2019). *Comparison of shear and compression jammed packings of frictional disks*. Granular Matter **21**, 109. [doi:10.1007/s10035-019-0964-9](https://doi.org/10.1007/s10035-019-0964-9).
