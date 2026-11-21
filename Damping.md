# 8. Damping

**Summary**
- Damping removes kinetic energy during `pack()` so particles reach a force‑balanced packing.
- Default `DampedDynamics()` places a dashpot on every contact:
  - Normal dashpot on approach/separation speed.
  - Tangential dashpot on sliding speed (if friction enabled).
  - Coefficients = 0.98 × critical value; tangential uses sliding mass (includes rotation).
  - Dashpots never pull; friction limit applies only to spring forces; no Stokes drag.
- For Hookean contacts and equal masses, damping matrix ∝ stiffness matrix ⇒ each vibration mode decays at rate ∝ ω² (high‑frequency modes die first).
- FIRE has no damping by default.

**Settings**

| Setting | Default | Options | Details |
|---|---|---|---|
| `DampedDynamics(damping=…)` | `ContactDamping(…)` | `ViscousRate`, `RelativeVelocityDamping`, *none* | Defaults |
| `ContactDamping(normal=…)` | `0.98` | ratio ≥ 0 | Normal dashpot |
| `ContactDamping(tangential=…)` | `0.98` | ratio ≥ 0; `0` disables | Tangential dashpot |
| `ContactDamping(tangential_mass=…)` | `:with_rotation` | `:pair` | Sliding mass |
| `ContactDamping(attractive=…)` | `false` | `true` | No pull |
| `ContactDamping(coulomb_limit=…)` | `:elastic` | `:total` | Friction limit |
| `DampedDynamics(drag=…)` | *none* | `StokesDrag(velocity=rate, spin=rate, during=:always)` | Optional drag |
| `FIRE(damping=…, drag=…)` | *none* | same as `DampedDynamics` | FIRE options |
| `ViscousRate(normal, tangential)` | `0.5, 0.5 (1/τ)` | any rates | Viscous damping |
| `RelativeVelocityDamping(rate)` | `0.5 (1/τ)` | any rate | Relative‑velocity damping |
| `StokesDrag(velocity, spin, during)` | `velocity` required; `spin=velocity`; `during=:always` | `during=:compression` | Stokes drag |

**Model**
- Contact kinematics (2D):
  - Normal speed $v_n = \hat n\cdot(\mathbf v_j-\mathbf v_i) = -\dot\delta$.
  - Slip speed $v_t = \hat t\cdot(\mathbf v_j-\mathbf v_i) - R_j\dot\theta_j - R_i\dot\theta_i$.
- Forces:
  - $F_n = \max(0,\,F_n^{\rm el} - \gamma_n v_n)$.
  - $F_t = F_t^{\rm el} - \gamma_t v_t$ (if friction on).
- Energy dissipated by dashpots: $P_{\rm damp}= \gamma_n v_n^2 + \gamma_t v_t^2$.

**Energy‑loss channels**

| Channel | Damps | Leaves undamped | Setting |
|---|---|---|---|
| Normal dashpot | Approach/separation $v_n$ | Sliding, rolling, drift | `ContactDamping(normal=…)` |
| Tangential dashpot | Slip $v_t$ (friction on) | Pure rolling, drift | `ContactDamping(tangential=…)` |
| Relative‑velocity dashpot | Full relative velocity | Spin‑in‑place, drift | `RelativeVelocityDamping(rate=…)` |
| Stokes drag (velocity) | Absolute velocity | None (also damps drift) | `StokesDrag(velocity=…)` |
| Stokes drag (spin) | Absolute spin | None | `StokesDrag(spin=…)` |
| Coulomb sliding | Sliding contacts | Stuck contacts | (part of friction model) |

**Selected derivations**
- *One contact – critical damping*: $M\ddot\delta + \gamma_n\dot\delta + k_n\delta = 0$, $\gamma_{\rm crit}=2\sqrt{M k_n}$, $\zeta=\gamma_n/\gamma_{\rm crit}$.
- *Mode decay*: quadratic eigenvalue problem $(\lambda^2 I + \lambda\Gamma + K_0)u=0$, decay rate $\beta=-\Re\lambda$, damping ratio $\zeta=\beta/\omega$.
