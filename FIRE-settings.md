# 14. FIRE settings

Design decision source: [DECISIONS.md §14](https://github.com/ColtonKawamura/SoftPack/blob/main/DECISIONS.md#14-fire-settings).
Status: pre-release (`0.1.0-DEV`); the engine in `src/` implements the settings on this page.

## Summary

FIRE, the Fast Inertial Relaxation Engine [Bitzek2006], is SoftPack's default minimizer
(`algorithm = FIRE()`, [§2](Default-packing), [§7](Algorithms-and-combinations)).
It is molecular dynamics with three changes: the velocity is steered toward the
force, the time step grows while the motion stays downhill, and the system is stopped
(all velocities set to zero) as soon as it starts to move uphill. SoftPack uses
FIRE 2.0 [Guenole2020], the revised algorithm that is LAMMPS's FIRE minimizer, with
LAMMPS's default parameters (Table 1 of [Guenole2020]) and its recommended
semi-implicit Euler integrator. By default FIRE runs with no contact damping and no
drag: its own velocity rules remove the energy ([§8](Damping)). The starting
time step is the `pack()` keyword `timestep` ([§12](Time-step)); every FIRE
step size is a multiple of it.

## Settings

All are fields of `FIRE(...)`, set as `pack(algorithm = FIRE(name = value))`. The
LAMMPS column is the matching `min_modify` keyword [LAMMPSminmodify]; the symbol column
is the one used on this page.

| Setting | Default | Options | LAMMPS | Symbol | Details |
|---|---|---|---|---|---|
| `timestep_max` | `10` | any value | `tmax` | $\Delta t_\text{max}/\Delta t_\text{start}$ | [Largest step](#largest-step-timestep_max) |
| `timestep_min` | `0.02` | any value | `tmin` | $\Delta t_\text{min}/\Delta t_\text{start}$ | [Smallest step](#smallest-step-timestep_min) |
| `steps_number_delay` | `20` | any integer | `delaystep` | $N_\text{delay}$ | [Delay](#delay-steps_number_delay) |
| `factor_timestep_grow` | `1.1` | any value | `dtgrow` | $f_\text{inc}$ | [Growth factor](#growth-and-shrink-factors) |
| `factor_timestep_shrink` | `0.5` | any value | `dtshrink` | $f_\text{dec}$ | [Shrink factor](#growth-and-shrink-factors) |
| `coefficient_mixing` | `0.25` | any value | `alpha0` | $\alpha_\text{start}$ | [Mixing coefficient](#mixing-coefficient-and-its-shrink-factor) |
| `factor_mixing_shrink` | `0.99` | any value | `alphashrink` | $f_\alpha$ | [Mixing shrink](#mixing-coefficient-and-its-shrink-factor) |
| `uphill_steps_number_max` | `2000` | any integer | `vdfmax` | $N_\text{uphill}$ | [Uphill limit](#uphill-limit-uphill_steps_number_max) |
| `use_inertia_correction` | `true` | `false` | `halfstepback` | – | [Half step back](#half-step-back-use_inertia_correction) |
| `use_initial_delay` | `true` | `false` | `initialdelay` | – | [Initial delay](#initial-delay-use_initial_delay) |
| `integrator` | `:semi_implicit_euler` | `:velocity_verlet` | `integrator` | – | [Integrator](#integrator-integrator) |
| `damping_model` | `nothing` | any `DampedDynamics` damping ([§8](Damping)) | – | – | [No damping](#no-damping-or-drag) |
| `drag_model` | `nothing` | `StokesDrag(...)` ([§8](Damping)) | – | – | [No damping](#no-damping-or-drag) |

$\Delta t_\text{start}$ is the starting step, set by `pack(timestep = ...)`
([§12](Time-step)), not by `FIRE`. Every value in the table except `damping_model` and
`drag_model` is a LAMMPS FIRE 2.0 default [Guenole2020] [LAMMPSminmodify].

---

### `FIRE(timestep_max = …)`

```julia
pack(                        # run the packing with the setting below
    algorithm = FIRE(        # FIRE minimizer with the setting below
        timestep_max = 10,   # largest step, 10 times the starting step (default)
    )                        # end of FIRE call
)                            # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings); steers velocities toward the force and zeroes them when motion turns uphill.
- `timestep_max = 10` **(default)** — maximum step size as a multiple of $\Delta t_\text{start}$.
  - The step is capped at $\Delta t_\text{max} = 10\,\Delta t_\text{start}$ each time it would grow beyond this limit.

$$\Delta t \leftarrow \min\!\left(f_\text{inc}\,\Delta t,\ \Delta t_\text{max}\right)$$

[Guenole2020] Table 1, `tmax` (10.0): "The maximum timestep is tmax × ∆t_start." The factor 10 matches the 2006 estimate: [Bitzek2006] "From a typical MD simulation time step ∆t_MD one can obtain an initial rough estimate of ∆t_max ∼ 10·∆t_MD." Allowed range: [Guenole2020] "tmax can be reduced to improve the stability but should range from 2 to 12." With SoftPack's defaults the largest step stays inside the integrator stability limit $\omega\,\Delta t < 2$ ([Worked numbers](#worked-numbers)).

---

### `FIRE(timestep_min = …)`

```julia
pack(                          # run the packing with the setting below
    algorithm = FIRE(          # FIRE minimizer with the setting below
        timestep_min = 0.02,   # smallest step, 0.02 times the starting step (default)
    )                          # end of FIRE call
)                              # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `timestep_min = 0.02` **(default)** — floor below which the step is not shrunk further, as a multiple of $\Delta t_\text{start}$.
  - A shrink is skipped rather than clamped when the result would go below this floor ([derivation](#the-smallest-step-is-a-floor-not-a-clamp)).

$$\Delta t \leftarrow f_\text{dec}\,\Delta t \quad \text{only if} \quad f_\text{dec}\,\Delta t \ge \Delta t_\text{min}$$

[Guenole2020] Table 1, `tmin` (0.02): "The minimum timestep is tmin × ∆t_start." From $\Delta t_\text{start}$ alone at most five consecutive shrinks are possible before the floor is reached; see [derivation](#the-smallest-step-is-a-floor-not-a-clamp).

---

### `FIRE(steps_number_delay = …)`

```julia
pack(                              # run the packing with the setting below
    algorithm = FIRE(              # FIRE minimizer with the setting below
        steps_number_delay = 20,   # downhill steps to wait before the step may grow (default)
    )                              # end of FIRE call
)                                  # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `steps_number_delay = 20` **(default)** — number of consecutive downhill steps that must pass after the last uphill event before $\Delta t$ may grow and $\alpha$ may shrink.
  - Its symbol in Algorithm 2 of [Guenole2020] is $N_\text{delay}$.
  - For details, see [Delay](#delay-steps_number_delay).

[Guenole2020] Table 1, `delaystep` (20): "Number of steps to wait after P < 0 before increasing ∆t." Why a delay at all: [Bitzek2006] "A short 'latency' time of N_min MD steps before accelerating the dynamics is important for the stability of the algorithm." The original 2006 value was $N_\text{min} = 5$.

---

### `FIRE(factor_timestep_grow = …)`

```julia
pack(                                 # run the packing with the setting below
    algorithm = FIRE(                 # FIRE minimizer with the setting below
        factor_timestep_grow = 1.1,   # factor by which the step grows on each downhill step (default)
    )                                 # end of FIRE call
)                                     # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `factor_timestep_grow = 1.1` **(default)** — multiplicative growth factor applied to $\Delta t$ on each downhill step after the delay ($f_\text{inc}$).
  - The step grows geometrically until it reaches $\Delta t_\text{max}$.

$$\Delta t \leftarrow \min\!\left(f_\text{inc}\,\Delta t,\ \Delta t_\text{max}\right), \qquad f_\text{inc} = 1.1$$

[Guenole2020] Table 1, `dtgrow` (1.1): "Factor by which ∆t is increased." [Bitzek2006] footnote 20: "f_inc larger than but near to one (avoid too fast acceleration)." From $\Delta t_\text{start}$, reaching $\Delta t_\text{max}$ takes $\lceil\ln 10/\ln 1.1\rceil = 25$ growth steps ([derivation](#how-fast-the-step-grows-and-the-mixing-fades)).

---

### `FIRE(factor_timestep_shrink = …)`

```julia
pack(                                   # run the packing with the setting below
    algorithm = FIRE(                   # FIRE minimizer with the setting below
        factor_timestep_shrink = 0.5,   # factor by which the step shrinks at each uphill step (default)
    )                                   # end of FIRE call
)                                       # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `factor_timestep_shrink = 0.5` **(default)** — multiplicative shrink factor applied to $\Delta t$ at each uphill step ($f_\text{dec}$).
  - The step halves unless the result would fall below $\Delta t_\text{min}$, in which case the shrink is skipped.

$$\Delta t \leftarrow f_\text{dec}\,\Delta t \quad \text{only if} \quad f_\text{dec}\,\Delta t \ge \Delta t_\text{min}, \qquad f_\text{dec} = 0.5$$

[Guenole2020] Table 1, `dtshrink` (0.5): "Factor by which ∆t is decreased." [Bitzek2006] footnote 20: "f_dec smaller than one but much larger than zero (avoid too heavy slowing down)."

---

### `FIRE(coefficient_mixing = …)`

```julia
pack(                                # run the packing with the setting below
    algorithm = FIRE(                # FIRE minimizer with the setting below
        coefficient_mixing = 0.25,   # starting value of the mixing coefficient alpha (default)
    )                                # end of FIRE call
)                                    # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `coefficient_mixing = 0.25` **(default)** — initial mixing weight $\alpha_\text{start}$.
  - At each downhill step the velocity is blended toward the force direction by:

$$\mathbf v \leftarrow (1 - \alpha)\,\mathbf v + \alpha\,|\mathbf v|\,\hat{\mathbf F}$$

$\alpha$ is reset to $\alpha_\text{start}$ after every uphill step, and is multiplied by `factor_mixing_shrink` on each downhill step once `steps_number_delay` steps have passed. [Guenole2020] Table 1, `alpha0` (0.25): "Coefficient for mixing velocity and force vectors." Their parameter study: "best values lie in a range from 0.10 to 0.25"; 0.25 is the top of that range (the original 2006 value was 0.1). [Bitzek2006] footnote 20: "α_start larger than, but near to zero (avoid too heavy damping)."

---

### `FIRE(factor_mixing_shrink = …)`

```julia
pack(                                  # run the packing with the setting below
    algorithm = FIRE(                  # FIRE minimizer with the setting below
        factor_mixing_shrink = 0.99,   # factor by which alpha shrinks on each downhill step (default)
    )                                  # end of FIRE call
)                                      # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `factor_mixing_shrink = 0.99` **(default)** — per-step reduction factor for $\alpha$ while the system moves downhill ($f_\alpha$),

$$\alpha \leftarrow f_\alpha\,\alpha, \qquad f_\alpha = 0.99$$

$\alpha$ halves every $\ln 2/(-\ln 0.99) \approx 69$ downhill steps after the delay, so velocity steering fades as the trajectory settles ([derivation](#how-fast-the-step-grows-and-the-mixing-fades)). [Guenole2020] Table 1, `alphashrink` (0.99): "Factor by which α is decreased." [Bitzek2006] footnote 20: "f_α smaller than, but near to one (mixing is efficient some time after restart)."

---

### `FIRE(uphill_steps_number_max = …)`

```julia
pack(                                     # run the packing with the setting below
    algorithm = FIRE(                     # FIRE minimizer with the setting below
        uphill_steps_number_max = 2000,   # uphill steps allowed before FIRE stops unconverged (default)
    )                                     # end of FIRE call
)                                         # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `uphill_steps_number_max = 2000` **(default)** — maximum number of consecutive uphill steps ($N_\text{uphill}$).
  - When this count is exceeded, FIRE stops and returns the packing with `converged = false` ([§6](A-packing-that-does-not-converge)).
  - For details, see [Uphill limit](#uphill-limit-uphill_steps_number_max).

[Guenole2020] Table 1, `vdfmax` (2000): "Exit after vdfmax consecutive iterations with P(t) < 0." What it catches: [Guenole2020] "This could happen when the system is stuck in a narrow valley, bouncing back and forth from the walls but never reaching the bottom." LAMMPS warns [LAMMPSminmodify]: "Note that in this case the system will NOT have reached your minimization criteria." Returning the packing flagged is a **SoftPack choice**, consistent with [§6](A-packing-that-does-not-converge).

---

### `FIRE(use_inertia_correction = …)`

```julia
pack(                                    # run the packing with the setting below
    algorithm = FIRE(                    # FIRE minimizer with the setting below
        use_inertia_correction = true,   # half step back at each uphill step, before zeroing velocities (default)
    )                                    # end of FIRE call
)                                        # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `use_inertia_correction = true` **(default)** — at every uphill step, move back half a timestep before zeroing the velocities,

$$\mathbf x \leftarrow \mathbf x - \tfrac{1}{2}\,\Delta t\,\mathbf v$$

The step back uses $\Delta t$ after any shrink; with $f_\text{dec} = 0.5$ this moves back a quarter of the last displacement ([derivation](#why-half-a-step-back)). [Guenole2020] Table 1, `halfstepback`: "yes activates the inertia correction." The correction places the system closer to the point where $W = 0$.

---

### `FIRE(use_initial_delay = …)`

```julia
pack(                               # run the packing with the setting below
    algorithm = FIRE(               # FIRE minimizer with the setting below
        use_initial_delay = true,   # initial delay on: no shrink or alpha reset early (default)
    )                               # end of FIRE call
)                                   # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `use_initial_delay = true` **(default)** — during the first `steps_number_delay` steps of the run, an uphill event still zeroes the velocities and may step back, but does not shrink $\Delta t$ or reset $\alpha$.
  - For details, see [Initial delay](#initial-delay-use_initial_delay).

[Guenole2020] Table 1, `initialdelay`: "yes activates the initial delay in modifying ∆t and α." Why it matters: the first step always has $W = 0$ because all velocities start at zero; without the initial delay FIRE would halve $\Delta t$ and reset $\alpha$ at once ([One FIRE 2.0 step](#one-fire-20-step)). The delay before step growth needs no switch: $N_+$ starts at zero, so growth waits `steps_number_delay` steps regardless.

---

### `FIRE(integrator = …)`

```julia
pack(                                        # run the packing with the setting below
    algorithm = FIRE(                        # FIRE minimizer with the setting below
        integrator = :semi_implicit_euler,   # semi-implicit (symplectic) Euler integrator (default)
    )                                        # end of FIRE call
)                                            # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `integrator = :semi_implicit_euler` **(default)** — symplectic (kick-then-drift) Euler: kick the velocity with the current force, mix it toward the force direction, then drift the positions with the updated velocity,

$$\mathbf v_{n+1} = \mathbf v_n + \Delta t\,\mathbf M^{-1}\mathbf F(\mathbf x_n), \qquad \mathbf x_{n+1} = \mathbf x_n + \Delta t\,\mathbf v_{n+1}$$

[Guenole2020] "Hence we recommend the usage of FIRE 2.0 with an Euler Implicit integrator." (Their "Euler Implicit" is the semi-implicit, symplectic Euler; LAMMPS calls it `eulerimplicit` [LAMMPSminmodify].) Preferred because: [Guenole2020] "Symplectic schemes like Euler semi-implicit (also called symplectic Euler), Leapfrog or Velocity Verlet are more robust against varying timesteps." Option: `:velocity_verlet` ([Options](#velocity-verlet)).

---

### `FIRE(damping_model = …, drag_model = …)`

```julia
pack(                              # run the packing with the setting below
    algorithm = FIRE(              # FIRE minimizer with the settings below
        damping_model = nothing,   # no contact dashpots; FIRE removes energy itself (default)
        drag_model    = nothing,   # no Stokes drag on velocities or spins (default)
    )                              # end of FIRE call
)                                  # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings); steers velocities toward the net force and zeroes them when motion turns uphill.
- `damping_model = nothing` **(default)** — no contact dashpots added to the elastic forces.
  - FIRE removes energy through its own velocity-steering and velocity-zeroing rules.
  - Additional dashpots are unnecessary. **SoftPack choice.**
  - For details, see [No damping or drag](#no-damping-or-drag).
- `drag_model = nothing` **(default)** — no Stokes drag on particle velocities or spins.
  - Both `damping_model` and `drag_model` accept the same values as for `DampedDynamics` ([§8](Damping)).

[Guenole2020] "Since the velocities are reset to zero at the beginning of the pseudo-dynamic run and also periodically during the run in FIRE 2.0, it turns out that both integrators are almost identical, as also confirmed by preliminary simulations."

---

## Model

### Symbols

On this page $W$ is the **power** (the FIRE papers and LAMMPS write $P$, which here is
the pressure of [§2](Default-packing)), and $\alpha$ is FIRE's **mixing
coefficient**, not the contact-law exponent of [§2](Default-packing) (both clashes
are listed in [notation.md](Notation)).

| Symbol | Meaning |
|---|---|
| $\mathbf x$ | all particle coordinates stacked into one vector (length $ND$ for $N$ particles in $D$ dimensions) |
| $\mathbf v = \dot{\mathbf x}$ | all velocities, stacked the same way |
| $E(\mathbf x)$ | elastic energy, the sum of the contact energies $U(\delta)$ of [§2](Default-packing) |
| $\mathbf F = -\nabla E$ | all elastic forces, stacked |
| $\mathbf M$ | diagonal mass matrix (particle masses, [§4](Mass)) |
| $\hat{\mathbf F} = \mathbf F/\lvert\mathbf F\rvert$ | unit vector along the force |
| $\lvert\cdot\rvert$ | Euclidean norm of the whole stacked vector |
| $W = \mathbf F\cdot\mathbf v$ | power |
| $\Delta t$ | current time step; $\Delta t_\text{start}$, $\Delta t_\text{max}$, $\Delta t_\text{min}$ its start, maximum and minimum |
| $\alpha$ | mixing coefficient, between 0 and 1 |
| $N_+$, $N_-$ | counts of consecutive steps with $W > 0$ and with $W \le 0$ |
| $i$ | step index, counted from the start of the run |
| $\tau = \sqrt{m_\text{ref}/k}$ | time unit ([§2](Default-packing), [§12](Time-step)) |

The vectors are global: FIRE uses one power, one $\alpha$ and one $\Delta t$ for the
whole packing, not one per particle.

### The continuous equation

[Bitzek2006] write FIRE as a modified equation of motion (their Eq. 1, in our
symbols)

$$\dot{\mathbf v}(t) = \mathbf M^{-1}\mathbf F(t) - s(t)\,\lvert\mathbf v(t)\rvert\left[\hat{\mathbf v}(t) - \hat{\mathbf F}(t)\right],$$

where $s(t) \ge 0$ is a rate (1/time). The first term is Newtonian dynamics. The second
turns the velocity toward the force without changing its magnitude to first order.
The sources call this rate $\gamma(t)$; it is renamed $s$ here because in SoftPack
$\gamma$ is a dashpot coefficient. The power decides what happens next: [Guenole2020]
"Uphill motion is avoided by computing the power P(t) = F(x(t))·v(t) and setting the
velocity to zero whenever P(t) ≤ 0."

### One FIRE 2.0 step

FIRE 2.0 is Algorithm 2 of [Guenole2020] with the integrator of their Appendix A.
Start: $\mathbf v = 0$, $\alpha = \alpha_\text{start}$, $\Delta t = \Delta t_\text{start}$,
$N_+ = N_- = 0$, $\mathbf F = \mathbf F(\mathbf x)$. Each step $i = 1, 2, \dots$:

**1. Power.** $W = \mathbf F\cdot\mathbf v$.

**2. Downhill ($W > 0$).** $N_+ \leftarrow N_+ + 1$, $N_- \leftarrow 0$. If
$N_+ > N_\text{delay}$:

$$\Delta t \leftarrow \min\left(f_\text{inc}\,\Delta t,\ \Delta t_\text{max}\right), \qquad \alpha \leftarrow f_\alpha\,\alpha .$$

**3. Uphill ($W \le 0$), the restart rule.** $N_+ \leftarrow 0$,
$N_- \leftarrow N_- + 1$. If $N_- > N_\text{uphill}$, stop: the run is returned with
`converged = false` ([§6](A-packing-that-does-not-converge)). Otherwise, unless
`use_initial_delay` is on and $i < N_\text{delay}$:

$$\Delta t \leftarrow f_\text{dec}\,\Delta t \ \ \text{only if}\ \ f_\text{dec}\,\Delta t \ge \Delta t_\text{min}, \qquad \alpha \leftarrow \alpha_\text{start}.$$

Then, with `use_inertia_correction` on, step back; in every case stop:

$$\mathbf x \leftarrow \mathbf x - \tfrac12\,\Delta t\,\mathbf v, \qquad \mathbf v \leftarrow 0,$$

and evaluate $\mathbf F(\mathbf x)$ again at the moved positions.

**4. Integrate and mix** (semi-implicit Euler, the default). With $\mathbf v$ and
$\mathbf F$ the values at the start of this stage:

$$\mathbf v' = \mathbf v + \Delta t\,\mathbf M^{-1}\mathbf F, \qquad \mathbf v_\text{new} = \begin{cases} (1-\alpha)\,\mathbf v' + \alpha\,\lvert\mathbf v\rvert\,\hat{\mathbf F} & W > 0,\\ \mathbf v' & W \le 0,\end{cases} \qquad \mathbf x_\text{new} = \mathbf x + \Delta t\,\mathbf v_\text{new}.$$

**5. New forces and convergence.** $\mathbf F \leftarrow \mathbf F(\mathbf x_\text{new})$;
apply SoftPack's convergence test ([§5](Convergence-criterion)).

The first step always takes the uphill branch: $\mathbf v = 0$ at the start, so
$W = 0$. With `use_initial_delay` on this costs nothing (the half step back moves nothing,
and $\Delta t$ and $\alpha$ are kept); without it, FIRE would halve $\Delta t$ on the
very first step. **SoftPack note**, from Algorithm 2.

The same step as pseudocode, with SoftPack's keyword names:

```text
x, F = x0, F(x0);  v = 0;  alpha = coefficient_mixing;  dt = dt_start
dt_max = timestep_max * dt_start;  dt_min = timestep_min * dt_start
n_down = 0;  n_up = 0
for i = 1, 2, ..., steps_number_max
    W = dot(F, v)
    if W > 0
        n_down += 1;  n_up = 0
        if n_down > steps_number_delay
            dt = min(factor_timestep_grow * dt, dt_max)
            alpha = factor_mixing_shrink * alpha
        end
        mix = true;  speed = norm(v)            # |v| before the kick
    else                                        # W <= 0: uphill, restart
        n_down = 0;  n_up += 1
        if n_up > uphill_steps_number_max: return (converged = false)
        if !(use_initial_delay && i < steps_number_delay)
            if factor_timestep_shrink * dt >= dt_min
                dt = factor_timestep_shrink * dt
            end
            alpha = coefficient_mixing
        end
        if use_inertia_correction: x = x - 0.5 * dt * v   # uses the new dt
        v = 0;  F = F(x)
        mix = false
    end
    v = v + dt * F ./ m                         # semi-implicit Euler: kick
    if mix: v = (1 - alpha) * v + alpha * speed * F / norm(F)
    x = x + dt * v                              # drift with the new velocity
    F = F(x)
    if converged(x, F): return (converged = true)   # §5
end
return (converged = false)                      # steps_number_max reached, §5 and §6
```

With `integrator = :velocity_verlet` (Algorithm 6 of [Guenole2020]) stage 4 becomes a
half kick, the mixing, a drift and a second half kick with the new force:

$$\mathbf v' = \mathbf v + \tfrac12\Delta t\,\mathbf M^{-1}\mathbf F(\mathbf x), \quad \mathbf v' \leftarrow (1-\alpha)\,\mathbf v' + \alpha\,\lvert\mathbf v\rvert\,\hat{\mathbf F} \ \ (P>0), \quad \mathbf x_\text{new} = \mathbf x + \Delta t\,\mathbf v', \quad \mathbf v_\text{new} = \mathbf v' + \tfrac12\Delta t\,\mathbf M^{-1}\mathbf F(\mathbf x_\text{new}).$$

Three details of the step come from the LAMMPS implementation [LAMMPSminfire] rather
than from the paper's printed algorithms; SoftPack has not yet decided them (see
[Open questions](#open-questions)):

- The mixing acts on the kicked velocity $\mathbf v'$.
  - Algorithm 4 of [Guenole2020] prints the first term as $(1-\alpha)\,\mathbf v(t)$, which would discard the kick.
  - Their Algorithms 5 and 6 and the LAMMPS code apply it to the updated velocity.
- The mixing magnitude is $\lvert\mathbf v\rvert$ from the start of the step, before the kick (LAMMPS).
  - Algorithms 5 and 6 of [Guenole2020] use the norm of the updated velocity.
- After a half step back, the forces are evaluated again at the moved positions before the kick (LAMMPS).
  - This costs one extra force evaluation per uphill step.

### FIRE 2.0 compared with the 2006 algorithm

[Bitzek2006] give the original rules F1–F5 (quoted from the authors' copy): "F3: if P >
0 and the number of steps since P was negative is larger than N_min, increase the time
step ∆t → min(∆t·f_inc, ∆t_max) and decrease α → α·f_α" and "F4: if P ≤ 0, decrease
time step ∆t → ∆t· f_dec, freeze the system v → 0 and set α back to α_start". FIRE 2.0
differs in these ways [Guenole2020]:

| | FIRE (2006) | FIRE 2.0 (SoftPack default) |
|---|---|---|
| Smallest step | none | $\Delta t_\text{min} = 0.02\,\Delta t_\text{start}$ |
| Uphill limit | none | stop after $N_\text{uphill} = 2000$ consecutive uphill steps |
| Half step back | no | yes, $\mathbf x \leftarrow \mathbf x - \tfrac12\Delta t\,\mathbf v$ |
| Initial delay | no | no $\Delta t$ shrink or $\alpha$ reset during the first $N_\text{delay}$ steps |
| Where the mixing is done | before the MD step (F2) | inside the integrator, after the kick |
| Parameters | $N_\text{min} = 5$, $\alpha_\text{start} = 0.1$ | $N_\text{delay} = 20$, $\alpha_\text{start} = 0.25$ |

[Guenole2020] describe two of these as "Adjustments for improved stability": "The
first adjustment consists of delaying the increase of ∆t and decrease α(t) for a few
steps after P(t) becomes negative. The second adjustment is to perform the mixing of
velocity and force vectors (v → (1−α)v + αF̂(x)|v|) just before the last part of the
time integration scheme, instead of at the beginning of the step."

## Derivations

### The power is minus the rate of change of the energy

By the chain rule,

$$\frac{dE}{dt} = \nabla E\cdot\dot{\mathbf x} = -\mathbf F\cdot\mathbf v = -P .$$

$W > 0$ means the energy is falling (downhill motion); $W \le 0$ means it is rising or
the system is at rest. This is why FIRE tests the sign of $W$ and nothing else.

### The mixing step is an Euler step of the steering term

Take one explicit Euler step of length $\Delta t$ of the steering term alone, using
$\lvert\mathbf v\rvert\,\hat{\mathbf v} = \mathbf v$:

$$\mathbf v \leftarrow \mathbf v - s\,\Delta t\,\lvert\mathbf v\rvert\left(\hat{\mathbf v} - \hat{\mathbf F}\right) = (1 - s\,\Delta t)\,\mathbf v + s\,\Delta t\,\lvert\mathbf v\rvert\,\hat{\mathbf F}.$$

This is the mixing rule with $\alpha = s\,\Delta t$, as [Bitzek2006] state: the mixing
results "from an Euler-discretization of the last term in eq. (1) with time step ∆t and
α = γ∆t" (their $\gamma$ is our $s$). Checked numerically: the two expressions agree to
round-off for random vectors. **SoftPack note.**

### Mixing never speeds the system up, and it raises the power

Let $\mathbf u = (1-\alpha)\,\mathbf v + \alpha\,\lvert\mathbf v\rvert\,\hat{\mathbf F}$ with
$0 \le \alpha \le 1$. By the triangle inequality,

$$\lvert\mathbf u\rvert \le (1-\alpha)\,\lvert\mathbf v\rvert + \alpha\,\lvert\mathbf v\rvert = \lvert\mathbf v\rvert,$$

so the mixing never adds kinetic energy. Its power is

$$\mathbf F\cdot\mathbf u = (1-\alpha)\,\mathbf F\cdot\mathbf v + \alpha\,\lvert\mathbf v\rvert\,\lvert\mathbf F\rvert \quad\Longrightarrow\quad \mathbf F\cdot\mathbf u - \mathbf F\cdot\mathbf v = \alpha\left(\lvert\mathbf v\rvert\,\lvert\mathbf F\rvert - \mathbf F\cdot\mathbf v\right) \ge 0$$

by the Cauchy–Schwarz inequality, with equality only when $\mathbf v$ already points
along $\mathbf F$. The mixing turns the motion toward steepest descent without adding
energy. Checked on $10^5$ random vectors (dimensions 2 to 19, random $\alpha$): no case
increased the speed or lowered the power beyond round-off. **SoftPack note.**

### How fast the step grows and the mixing fades

After a restart the step grows only once $N_+ > N_\text{delay}$, by $f_\text{inc}$ per
downhill step, until it reaches $\Delta t_\text{max}$. Starting from
$\Delta t_\text{start}$ this takes

$$n_\text{grow} = \left\lceil \frac{\ln(\Delta t_\text{max}/\Delta t_\text{start})}{\ln f_\text{inc}} \right\rceil = \left\lceil \frac{\ln 10}{\ln 1.1} \right\rceil = \lceil 24.16 \rceil = 25$$

growth steps (the 25th is cut to $\Delta t_\text{max}$ by the $\min$), so at least
$N_\text{delay} + n_\text{grow} = 20 + 25 = 45$ consecutive downhill steps. The mixing
coefficient shrinks on the same steps, $\alpha_n = \alpha_\text{start} f_\alpha^{\,n}$
after $n$ of them, and keeps shrinking after $\Delta t$ has reached $\Delta t_\text{max}$.
It halves every $\ln 2/(-\ln f_\alpha) = 68.97$ steps. **SoftPack note.**

### The smallest step is a floor, not a clamp

Algorithm 2 of [Guenole2020] shrinks the step only if the result stays at or above
$\Delta t_\text{min}$ ("if ∆tf_dec ≥ ∆t_min then ∆t ← ∆tf_dec"); otherwise it leaves it
unchanged. It does not set $\Delta t \leftarrow \max(f_\text{dec}\Delta t, \Delta t_\text{min})$.
From $\Delta t_\text{start}$ with no growth in between, the allowed shrinks satisfy
$0.5^n \ge 0.02$, that is $n \le \ln 0.02/\ln 0.5 = 5.64$: five shrinks, down to
$\Delta t_\text{start}/32 = 0.03125\,\Delta t_\text{start}$. Steps closer to
$\Delta t_\text{min}$ are reachable only after growth. With at most $a = 25$ consecutive
growths the smallest reachable value of $1.1^a\,0.5^b \ge 0.02$ is 0.02026; with more
growths the sequence gets arbitrarily close to the floor (0.02009 at $a = 39$, and
$1.1^a\,0.5^b$ is dense in $\ln$ space, so no finite $a$ is a lower bound). The step
never goes below $\Delta t_\text{min}$. **SoftPack note** (computed).

### Why half a step back

With semi-implicit Euler the last move was $\mathbf x(t) - \mathbf x(t-\Delta t) = \Delta t\,\mathbf v(t)$. If $W$ turned non-positive during that move, the minimum along
the direction of motion lies somewhere inside it. [Guenole2020]: "One could correct
overshoot by moving backwards for one entire step ∆t and then re-starting the motion
at time t−∆t. This will undo the uphill motion as expected, but could keep the
trajectory too far from where P(t) = 0. A less aggressive correction is to move
backward for half a timestep (0.5∆t)." Without further information the midpoint
halves the largest possible error. **SoftPack note.**

In Algorithm 2 (line 28) and in LAMMPS [LAMMPSminfire] the step back uses $\Delta t$
**after** the shrink of stage 3. With $f_\text{dec} = 0.5$ the system therefore moves
back by a quarter of the last displacement; during the initial delay, or when the
shrink is skipped at $\Delta t_\text{min}$, it moves back by half.

### Stability of the integrator at the largest step

For one undamped mode $\ddot x = -\omega^2 x$, a semi-implicit Euler step with
$h = \omega\,\Delta t$ maps $(x, \dot x/\omega)$ by

$$\begin{pmatrix} x \\ \dot x/\omega \end{pmatrix}_{n+1} = \begin{pmatrix} 1-h^2 & h \\ -h & 1 \end{pmatrix}\begin{pmatrix} x \\ \dot x/\omega \end{pmatrix}_{n},$$

with determinant 1 and trace $2 - h^2$. Both eigenvalues have modulus 1 when
$\lvert 2 - h^2\rvert < 2$, so the step is stable for $\omega\,\Delta t < 2$ (at $h = 2$
the amplitude grows linearly; above it, exponentially). Velocity Verlet has the same
trace and the same limit. Checked by iteration: $h = 1.9$ stays bounded, $h = 2.01$
blows up. FIRE's mixing cannot destabilize the step, because it never increases the
speed (above). **SoftPack note.**

## Defaults and their reasons

`FIRE()` uses the FIRE 2.0 defaults of LAMMPS, listed in Table 1 of [Guenole2020]:
"Arguments of the command min_modify in LAMMPS that define the parameters of the FIRE
2.0 minimization method. Default values are in brackets." The current LAMMPS manual
lists the same values [LAMMPSminmodify]: "For the fire style, the option defaults are
integrator = eulerimplicit, tmax = 10.0, tmin = 0.02, delaystep = 20, dtgrow = 1.1,
dtshrink = 0.5, alpha0 = 0.25, alphashrink = 0.99, vdfmax = 2000, halfstepback = yes
and initialdelay = yes." LAMMPS's `fire` style is FIRE 2.0 [LAMMPSminstyle]: "This
style correspond to an optimized version described in (Guenole) that include
different time integration schemes and default parameters."

### Starting step

```julia
pack(                                                         # run the packing
    timestep = CollisionTime(fraction_collision_time = 1/50   # timestep of 1/50 of the collision time, the starting step
))                                                            # end of CollisionTime and pack calls
```

**Decision** ([§12](Time-step)). FIRE starts at the dynamics time step,
$\Delta t_\text{start} = t_\text{col}/50$, and adapts from there.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `timestep = CollisionTime(fraction_collision_time = 1/50)` — the default: 1/50 of the shortest binary collision time, the starting step ([§12](Time-step#collisiontime-default)).
- [Guenole2020] "In any case, we recommend to set the simulation timestep (command
  timestep in LAMMPS) to the same value as in MD at low temperature."
- [LAMMPSminstyle] "For fire, the default timestep is recommended to be equal to the
  one you would normally use for dynamics simulations."

### Largest step (`timestep_max`)

```julia
pack(                                    # run the packing
    algorithm = FIRE(timestep_max = 10   # FIRE minimizer; largest step is 10 starting steps
))                                       # end of FIRE and pack calls
```

**Decision.** $\Delta t_\text{max} = 10\,\Delta t_\text{start}$.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `timestep_max = 10` — the default: largest step, 10 times the starting step ([FIRE(timestep_max = …)](#firetimestep_max--)).
- Table 1 of [Guenole2020], `tmax` (10.0): "The maximum timestep is tmax × ∆t_start".
- The same factor as the 2006 rule of thumb, [Bitzek2006] "From a typical MD
  simulation time step ∆t_MD one can obtain an initial rough estimate of ∆t_max ∼ 10·
  ∆t_MD."
- Its range: [Guenole2020] "tmax can be reduced to improve the stability but should
  range from 2 to 12, and alpha0 should range from 0.10 to 0.25."
- With SoftPack's defaults it stays inside the integrator's stability limit
  ([Worked numbers](#worked-numbers)). **SoftPack note.**

### Smallest step (`timestep_min`)

```julia
pack(                                      # run the packing
    algorithm = FIRE(timestep_min = 0.02   # FIRE minimizer; smallest step is 0.02 starting steps
))                                         # end of FIRE and pack calls
```

**Decision.** $\Delta t_\text{min} = 0.02\,\Delta t_\text{start}$, a floor that a shrink
may not cross ([derivation](#the-smallest-step-is-a-floor-not-a-clamp)).

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `timestep_min = 0.02` — the default: smallest step, 0.02 times the starting step ([FIRE(timestep_min = …)](#firetimestep_min--)).
- Table 1 of [Guenole2020], `tmin` (0.02): "The minimum timestep is tmin × ∆t_start".

### Delay (`steps_number_delay`)

```julia
pack(                                          # run the packing
    algorithm = FIRE(steps_number_delay = 20   # FIRE minimizer; wait 20 downhill steps before growth
))                                             # end of FIRE and pack calls
```

**Decision.** After an uphill step, wait until more than 20 consecutive downhill steps
have passed before the step grows and the mixing coefficient shrinks.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `steps_number_delay = 20` — the default: number of downhill steps to wait after an uphill step ([FIRE(delay = …)](#firesteps_number_delay--)).
- Table 1 of [Guenole2020], `delaystep` (20): "Number of steps to wait after P < 0 before increasing ∆t".
  - In Algorithm 2 the same test also delays the shrink of $\alpha$.
- Why a delay at all: [Bitzek2006] "A short ‘latency’ time of N_min MD steps before accelerating the dynamics is important for the stability of the algorithm."
  - The 2006 value was $N_\text{min} = 5$.

### Growth and shrink factors

```julia
pack(                                               # run the packing
    algorithm = FIRE(factor_timestep_grow = 1.1     # FIRE minimizer; step grows by factor 1.1
))                                                  # end of FIRE and pack calls
pack(                                               # run the packing
    algorithm = FIRE(factor_timestep_shrink = 0.5   # FIRE minimizer; step shrinks by factor 0.5
))                                                  # end of FIRE and pack calls
```

**Decision.** The step grows by $f_\text{inc} = 1.1$ per downhill step after the delay
and shrinks by $f_\text{dec} = 0.5$ at each uphill step.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `factor_timestep_grow = 1.1` — the default: growth factor per downhill step after the delay ([FIRE(factor_timestep_grow = …)](#firefactor_timestep_grow--)).
- `factor_timestep_shrink = 0.5` — the default: shrink factor per uphill step ([FIRE(factor_timestep_shrink = …)](#firefactor_timestep_shrink--)).
- Table 1 of [Guenole2020]: `dtgrow` (1.1) "Factor by which ∆t is increased", `dtshrink` (0.5) "Factor by which ∆t is decreased".
  - The same values as in 2006, [Bitzek2006] "N_min = 5, f_inc = 1.1, f_dec = 0.5, α_start = 0.1 and f_α = 0.99".
- What they should satisfy, [Bitzek2006] (footnote 20): "f_inc larger than but near to
  one (avoid too fast acceleration); f_dec smaller than one but much larger than zero
  (avoid too heavy slowing down)".

### Mixing coefficient and its shrink factor

```julia
pack(                                              # run the packing
    algorithm = FIRE(coefficient_mixing = 0.25     # FIRE minimizer; mixing starts at alpha 0.25
))                                                 # end of FIRE and pack calls
pack(                                              # run the packing
    algorithm = FIRE(factor_mixing_shrink = 0.99   # FIRE minimizer; alpha shrinks by factor 0.99
))                                                 # end of FIRE and pack calls
```

**Decision.** $\alpha$ starts at $\alpha_\text{start} = 0.25$, is reset to it at every
uphill step, and is multiplied by $f_\alpha = 0.99$ at each downhill step after the
delay.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `coefficient_mixing = 0.25` — the default: initial mixing weight $\alpha_\text{start}$ ([FIRE(coefficient_mixing = …)](#firecoefficient_mixing--)).
- `factor_mixing_shrink = 0.99` — the default: factor by which $\alpha$ shrinks on each downhill step after the delay ([FIRE(factor_mixing_shrink = …)](#firefactor_mixing_shrink--)).
- Table 1 of [Guenole2020]: `alpha0` (0.25) "Coefficient for mixing velocity and force
  vectors", `alphashrink` (0.99) "Factor by which α is decreased".
- The measured range, [Guenole2020] (their parameter study): "best values lie in a
  range from 0.10 to 0.25". 0.25 is the top of it; the 2006 value was 0.1.
- What they should satisfy, [Bitzek2006] (footnote 20): "α_start larger than, but near
  to zero (avoid too heavy damping); f_α smaller than, but near to one (mixing is
  efficient some time after restart)."

### Uphill limit (`uphill_steps_number_max`)

```julia
pack(                                                 # run the packing
    algorithm = FIRE(uphill_steps_number_max = 2000   # FIRE minimizer; uphill limit of 2000 consecutive steps
))                                                    # end of FIRE and pack calls
```

**Decision.** Stop when the count of consecutive uphill steps exceeds 2000, and return
the packing with `converged = false` ([§6](A-packing-that-does-not-converge)).

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `uphill_steps_number_max = 2000` — the default: consecutive uphill steps before FIRE stops unconverged ([FIRE(uphill_steps_number_max = …)](#fireuphill_steps_number_max--)).
- Table 1 of [Guenole2020], `vdfmax` (2000): "Exit after vdfmax consecutive iterations with P(t) < 0".
  - Algorithm 2 tests $N_- > N_\text{uphill}$, so the run stops at the 2001st consecutive uphill step.
- What it catches, [Guenole2020]: "This could happen when the system is stuck in a narrow valley, bouncing back and forth from the walls but never reaching the bottom."
  - LAMMPS warns [LAMMPSminmodify]: "Note that in this case the system will NOT have reached your minimization criteria."
- Returning the packing flagged, where LAMMPS ends the minimization: **SoftPack
  choice**, to match [§6](A-packing-that-does-not-converge).

### Half step back (`use_inertia_correction`)

```julia
pack(                                                # run the packing
    algorithm = FIRE(use_inertia_correction = true   # FIRE minimizer; half step back at each uphill step
))                                                   # end of FIRE and pack calls
```

**Decision.** At every uphill step, move back by $\tfrac12\Delta t\,\mathbf v$ before
zeroing the velocities.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `use_inertia_correction = true` — the default: a half step back at each uphill step ([FIRE(use_inertia_correction = …)](#fireuse_inertia_correction--)).
- `use_inertia_correction` is the name [Guenole2020] give it: LAMMPS `halfstepback`, "yes activates the inertia correction" (Table 1).
  - The reason is the overshoot quoted under [Why half a step back](#why-half-a-step-back).

### Initial delay (`use_initial_delay`)

```julia
pack(                                           # run the packing
    algorithm = FIRE(use_initial_delay = true   # FIRE minimizer; initial delay also applies at run start
))                                              # end of FIRE and pack calls
```

**Decision.** During the first `steps_number_delay` steps of the run, an uphill step still zeroes
the velocities (and steps back), but does not shrink $\Delta t$ or reset $\alpha$.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `use_initial_delay = true` — the default: the initial delay also applies at the start of the run ([FIRE(use_initial_delay = …)](#fireuse_initial_delay--)).
- Table 1 of [Guenole2020], `initialdelay`: "yes activates the initial delay in modifying ∆t and α".
  - Algorithm 2, line 22: "if not (initialdelay and i < N_delay)".
- Why it matters: the first step always has $W = 0$ (the velocities start at zero), so
  without the initial delay FIRE would halve $\Delta t$ and reset $\alpha$ at once
  ([One FIRE 2.0 step](#one-fire-20-step)). **SoftPack note.**
- The delay before the step can grow needs no switch at the start: $N_+$ starts at 0,
  so growth waits $N_\text{delay}$ steps anyway.

### Integrator (`integrator`)

```julia
pack(                                                    # run the packing
    algorithm = FIRE(integrator = :semi_implicit_euler   # FIRE minimizer; semi-implicit Euler integrator
))                                                       # end of FIRE and pack calls
```

**Decision.** Semi-implicit (symplectic) Euler: kick, then drift with the new velocity,

$$\mathbf v_{n+1} = \mathbf v_n + \Delta t\,\mathbf M^{-1}\mathbf F(\mathbf x_n), \qquad \mathbf x_{n+1} = \mathbf x_n + \Delta t\,\mathbf v_{n+1},$$

with the mixing between the two. `:velocity_verlet` is the option.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `integrator = :semi_implicit_euler` — the default: symplectic (kick-then-drift) Euler ([FIRE(integrator = …)](#fireintegrator--)).
- [Guenole2020] "Hence we recommend the usage of FIRE 2.0 with an Euler Implicit integrator."
  - Their "Euler Implicit" is the semi-implicit, or symplectic, Euler scheme: LAMMPS calls `eulerimplicit` "symplectic Euler" [LAMMPSminmodify].
- Why a symplectic scheme: [Guenole2020] "Symplectic schemes like Euler semi-implicit (also called symplectic Euler), Leapfrog or Velocity Verlet are more robust against varying timesteps".
  - In their summary, "A non-symplectic scheme like Euler explicit should not be used."

### No damping or drag

```julia
pack(                                                                # run the packing
    algorithm = FIRE(damping_model = nothing, drag_model = nothing   # FIRE minimizer with no damping and no drag
))                                                                   # end of FIRE and pack calls
```

**Decision** ([§8](Damping)). FIRE runs without contact damping or Stokes drag.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `damping_model = nothing` — the default: no contact dashpots ([FIRE(damping = …, drag = …)](#firedamping_model---drag_model--)).
- `drag_model = nothing` — the default: no Stokes drag ([FIRE(damping = …, drag = …)](#firedamping_model---drag_model--)).
- FIRE removes energy by steering and by zeroing the velocities: [Guenole2020] "Since the velocities are reset to zero at the beginning of the pseudo-dynamic run and also periodically during the run in FIRE 2.0, it turns out that both integrators are almost identical, as also confirmed by preliminary simulations.".
  - **SoftPack choice.** Both settings accept the same values as for `DampedDynamics` ([§7](Algorithms-and-combinations): every combination is allowed).

## Options

### Velocity Verlet

```julia
pack(                                                # run the packing
    algorithm = FIRE(integrator = :velocity_verlet   # FIRE minimizer; velocity Verlet integrator instead
))                                                   # end of FIRE and pack calls
```

The half-kick form in [One FIRE 2.0 step](#one-fire-20-step). One extra half kick per
step, same stability limit $\omega\,\Delta t < 2$. In the tests of [Guenole2020] it
"performs slightly better than the others in problems 1, 3 and 5, but not in problems
2 and 4", with stability problems in some cases; that is why it is not the default.
LAMMPS also offers `leapfrog` and `eulerexplicit` [LAMMPSminmodify]; SoftPack offers
neither.

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `integrator = :velocity_verlet` — the alternative to the default integrator ([FIRE(integrator = …)](#fireintegrator--)).

### Other parameter values

Every parameter takes any value. [Guenole2020] give the useful ranges: `tmax` from 2
to 12 and `alpha0` from 0.10 to 0.25 (quoted above), and "Generally, large values of
tmax will benefit from lower values of alpha0, around 0.10 – 0.15." Lowering
`timestep_max` trades speed for stability.

### Switching off the FIRE 2.0 additions

```julia
pack(                                                                            # run the packing
    algorithm = FIRE(use_inertia_correction = false, use_initial_delay = false   # FIRE minimizer without the half step back and initial delay
))                                                                               # end of FIRE and pack calls
```

Removes the half step back and the initial delay. LAMMPS lists the settings that make
its FIRE "behave similarly to the previous version" [LAMMPSminmodify]:
`integrator eulerexplicit tmax 10.0 tmin 0.0 delaystep 5 dtgrow 1.1 dtshrink 0.5
alpha0 0.1 alphashrink 0.99 vdfmax 100000 halfstepback no initialdelay no`. In SoftPack
keywords this is
`FIRE(timestep_min = 0.0, steps_number_delay = 5, coefficient_mixing = 0.1, uphill_steps_number_max = 100000, use_inertia_correction = false, use_initial_delay = false)`,
except the explicit Euler integrator, which SoftPack does not offer. **SoftPack note**
(a keyword mapping, not a decision).

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `use_inertia_correction = false` — switches off the half step back ([FIRE(use_inertia_correction = …)](#fireuse_inertia_correction--)).
- `use_initial_delay = false` — switches off the initial delay ([FIRE(use_initial_delay = …)](#fireuse_initial_delay--)).

### Damping or drag with FIRE

```julia
pack(                                                                             # run the packing
    algorithm = FIRE(damping_model = ContactDamping(ratio_damping_normal = 0.98   # FIRE minimizer with contact dashpots, normal ratio 0.98
), drag_model = nothing))                                                         # closes ContactDamping; no drag; end of FIRE and pack calls
```

Allowed ([§7](Algorithms-and-combinations), [§8](Damping)); the dashpot and
drag forces are added to the elastic forces. Not needed for FIRE to stop. How FIRE's power test treats them is not designed ([Open questions](#open-questions)).

- `pack(...)` — [runs the packing](Interface-and-naming).
- `algorithm = FIRE(...)` — [Fast Inertial Relaxation Engine](FIRE-settings).
- `damping_model = ContactDamping(ratio_damping_normal = 0.98)` — contact dashpots with the normal ratio at 0.98 ([ContactDamping(normal = …)](Damping#contactdampingratio_damping_normal--)).
- `ratio_damping_normal = 0.98` — set the normal dashpot to 98% of the contact's critical value ([§8](Damping)).
- `drag_model = nothing` — no Stokes drag ([FIRE(damping = …, drag = …)](#firedamping_model---drag_model--)).

## Worked numbers

Defaults: `Hookean(stiffness = 1.0)`, `EqualMass(1.0)`, so $k = 1$, $m = 1$, the pair
mass $M_n = m/2$ and $\tau = \sqrt{m/k} = 1$. Computed in Python. **SoftPack note.**

| Quantity | Formula | Value |
|---|---|---|
| Collision time | $t_\text{col} = \pi\sqrt{M_n/k}$ ([§12](Time-step)) | $2.2214\,\tau$ |
| Starting step | $\Delta t_\text{start} = t_\text{col}/50$ | $0.044429\,\tau$ |
| Largest step | $\Delta t_\text{max} = 10\,\Delta t_\text{start} = t_\text{col}/5$ | $0.44429\,\tau$ |
| Smallest step | $\Delta t_\text{min} = 0.02\,\Delta t_\text{start} = t_\text{col}/2500$ | $8.8858\times10^{-4}\,\tau$ |
| Smallest step reached from $\Delta t_\text{start}$ by shrinks alone | $\Delta t_\text{start}/32$ | $1.3884\times10^{-3}\,\tau$ |
| Growth steps from $\Delta t_\text{start}$ to $\Delta t_\text{max}$ | $\lceil\ln 10/\ln 1.1\rceil$ | 25 |
| Downhill steps from a restart to $\Delta t_\text{max}$ | $N_\text{delay} + 25$ | 45 |
| $\alpha$ after 25 growth steps | $0.25 \times 0.99^{25}$ | 0.1945 |
| Steps for $\alpha$ to halve | $\ln 2/(-\ln 0.99)$ | 68.97 |
| Steering rate at the start | $s = \alpha_\text{start}/\Delta t_\text{start}$ | $5.63/\tau$ |
| One contact at $\Delta t_\text{max}$ | $\omega_c\,\Delta t_\text{max} = \pi/5$, $\omega_c = \sqrt{k/M_n}$ | 0.628 |
| Fastest packing mode at $\Delta t_\text{max}$, 2D ($z = 4$) | $\sqrt{z}\,\omega_c\,\Delta t_\text{max}$ | 1.257 |
| Fastest packing mode at $\Delta t_\text{max}$, 3D ($z = 6$) | $\sqrt{z}\,\omega_c\,\Delta t_\text{max}$ | 1.539 |

The last three rows use the estimate of [§8](Damping) that the fastest vibration
of a packing is at most about $\sqrt{z}$ times faster than one contact. All are below the
stability limit $\omega\,\Delta t = 2$, so with the default contact law and masses the
largest FIRE step stays stable without damping. For `Hertzian` contacts the margin
depends on the stiffness at the largest overlap ([§12](Time-step)).

The pseudocode above was run on a test energy with four decoupled modes of stiffness
1, 0.1, 0.01 and 0.001 ($m = 1$, $\Delta t_\text{start} = \pi/50$): it reached a
largest force below $10^{-10}$ in under 1000 steps, with and without the half step
back. This checks the pseudocode, not FIRE's speed on packings. **SoftPack note.**

## Open questions

- **Mixing details.** Which velocity the mixing magnitude uses ($\lvert\mathbf v\rvert$ before the kick, as in LAMMPS, or after it, as in Algorithms 5 and 6 of [Guenole2020]) is not in the design doc.
  - Neither is what happens when $\mathbf F = 0$ ($\hat{\mathbf F}$ undefined; LAMMPS drops the force term when $\lvert\mathbf F\rvert^2 \le 10^{-20}$ [LAMMPSminfire]).
- **Friction and rotation.** With friction on, FIRE must also move rotations.
  - Whether the power includes the torques ($W = \sum_i \mathbf F_i\cdot\mathbf v_i + \sum_i \mathbf T_i\cdot\boldsymbol\omega_i$) and how spins enter the global norm $\lvert\mathbf v\rvert$ is not designed.
  - FIRE + friction is non-standard ([§7](Algorithms-and-combinations)).
  - [Bitzek2006] warn that the algorithm:
    - "assumes that all degrees of freedom are comparable. All the velocities should be on the same scale, which for hetero-nuclear systems can be roughly achieved by setting all the atom masses equal."
  - SoftPack's default `EqualMass` does this.
  - `Density` masses and spins do not.
- **Displacement cap.** LAMMPS also limits how far any particle moves in one FIRE step [LAMMPSminmodify]: "For the quickmin and fire minimization styles, the dmax setting is how far any atom can move in a single iteration (timestep)" (default `dmax` = 0.1 distance units).
  - The design doc has no such cap.
- **Damping and drag inside FIRE.** Whether $W$ uses the total force (elastic plus
  dashpot plus drag) or the elastic force only, when `damping_model` or `drag_model` is set.
- **Reaching the target pressure.** FIRE minimizes at a fixed box after every compression step, starting from rest with its counters reset ([§2](Default-packing#isotropic-compression)).
  - Whether the counters should instead carry over from one step to the next has not been tried.
- **Exact restarts.** [§6](A-packing-that-does-not-converge) requires a stopped and restarted run to end with the same packing.
  - For FIRE the file must then hold $\mathbf v$, $\Delta t$, $\alpha$, $N_+$, $N_-$ and the step index $i$ (which `use_initial_delay` uses).
  - A restart must not start a new initial delay or reset $\Delta t$ to $\Delta t_\text{start}$ (**SoftPack note**, derived from §6 and Algorithm 2).
- **Parameter checks.** LAMMPS rejects `tmax < tmin`, `dtgrow < 1` and `dtshrink > 1` [LAMMPSminfire].
  - The design doc says "any value".

## Related pages

- [§2 Default packing](Default-packing): FIRE is the default algorithm.
- [§5 Convergence criterion](Convergence-criterion): SoftPack's stopping test
  replaces LAMMPS's force-norm test inside FIRE.
- [§6 A packing that does not converge](A-packing-that-does-not-converge):
  `converged = false`, restarts.
- [§7 Algorithms and combinations](Algorithms-and-combinations): FIRE with
  friction.
- [§8 Damping](Damping): FIRE's `damping_model` and `drag_model`.
- [§12 Time step](Time-step): the starting step.
- [§0 Every default at a glance](Every-default-at-a-glance),
  [Notation](Notation), [References](References).

## References

- **[Bitzek2006]** Erik Bitzek, Pekka Koskinen, Franz Gähler, Michael Moseler, Peter Gumbsch (2006). *Structural Relaxation Made Simple*. Physical Review Letters **97**, 170201. [doi:10.1103/physrevlett.97.170201](https://doi.org/10.1103/physrevlett.97.170201).
- **[Guenole2020]** Julien Guénolé, Wolfram G. Nöhring, Aviral Vaid, Frédéric Houllé, Zhuocheng Xie, Aruna Prakash, Erik Bitzek (2020). *Assessment and optimization of the fast inertial relaxation engine (fire) for energy minimization in atomistic simulations and its implementation in lammps*. Computational Materials Science **175**, 109584. [doi:10.1016/j.commatsci.2020.109584](https://doi.org/10.1016/j.commatsci.2020.109584).
- **[LAMMPSminfire]** Julien Guénolé, Erik Bitzek, LAMMPS developers. *LAMMPS source code: src/min_fire.cpp*. <https://github.com/lammps/lammps/blob/9ce13d52969247824d3e2575c3672e6605d7da9e/src/min_fire.cpp>. Commit 9ce13d5 (2026-07-10). Accessed 2026-11-20.
- **[LAMMPSminmodify]** LAMMPS developers. *LAMMPS documentation: min_modify command*. <https://docs.lammps.org/min_modify.html>. Accessed 2026-11-20.
- **[LAMMPSminstyle]** LAMMPS developers. *LAMMPS documentation: min_style command*. <https://docs.lammps.org/min_style.html>. Accessed 2026-11-20.
