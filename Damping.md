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

| Setting | Default | Options | Reason |
|---|---|---|---|
| `DampedDynamics(damping=…)` | `ContactDamping(…)` – default because it yields Rayleigh‑type proportional damping (smooth mode decay) [Agnolin2007] | `ViscousRate` [Santos2024], `RelativeVelocityDamping` [Vagberg2014], *none* (no damping) – for cases where contact damping is undesired | Provides flexibility for different physical models; default chosen for most simulations |
| `ContactDamping(normal=…)` | `0.98` – strong dissipation, near critical damping, fast convergence [Agnolin2007] | Any ratio ≥ 0 – allows tuning damping strength | Empirically shown to give rapid equilibration without overdamping [Gilabert2007] |
| `ContactDamping(tangential=…)` | `0.98` – same rationale for tangential direction with matched stiffness [Agnolin2007] | Any ratio ≥ 0; `0` disables tangential dashpot – to model frictionless sliding | Tangential damping at this ratio yields proportional damping across modes [Somfai2005] |
| `ContactDamping(tangential_mass=…)` | `:with_rotation` – includes particle rotation, giving realistic sliding mass [Derivation 2] | `:pair` – uses pair mass only | Sliding mass with rotation gives correct effective mass for tangential dissipation (see rigid‑body analysis) |
| `ContactDamping(attractive=…)` | `false` – dashpots never pull, preserving cohesionless particle physics [Somfai2005] | `true` – allows attractive dashpot forces (rarely needed) | Prevents non‑physical attractive forces in granular packings [LAMMPSgran] |
| `ContactDamping(coulomb_limit=…)` | `:elastic` – friction limit applied only to elastic forces, matching design choice [Agnolin2007] | `:total` – limit on total force including dashpot | Keeps frictional dissipation confined to elastic contacts [Agnolin2007] |
| `DampedDynamics(drag=…)` | *none* – contact damping alone is sufficient for most packings; drag adds extra time scale only when needed [Shimada2026] | `StokesDrag(velocity=rate, spin=rate, during=:always)` – adds global viscous drag [Shimada2026] | Drag is optional; default keeps model minimal |
| `FIRE(damping=…, drag=…)` | *none* – FIRE already removes energy via velocity scaling [Guenole2020] | Same as `DampedDynamics` – if user wants additional damping | FIRE’s own scheme suffices; defaults avoid double damping |
| `ViscousRate(normal, tangential)` | `0.5, 0.5 (1/τ)` – commonly used rates in literature for viscous damping [Santos2024] | Any rates – to tune damping strength | Provides simple linear dashpot proportional to mass |
| `RelativeVelocityDamping(rate)` | `0.5 (1/τ)` – standard rate for relative‑velocity damping in soft‑core models [Vagberg2014] | Any rate – to adjust dissipation | Damps both normal and tangential motion uniformly |
| `StokesDrag(velocity, spin, during)` | *none* – not needed for baseline simulations; added only when global damping is required [Shimada2026] | `StokesDrag(velocity=rate, spin=rate, during=:always)` – constant drag; `during=:compression` – drag only during compression phase | Allows optional global damping; default omits it for simplicity |


```julia
# Example: default damping configuration
DampedDynamics(
    damping = ContactDamping(
        normal = 0.98,
        tangential = 0.98,
        tangential_mass = :with_rotation,
        attractive = false,
        coulomb_limit = :elastic
    )
)
```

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
