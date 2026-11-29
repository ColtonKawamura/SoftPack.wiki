# Centered velocity Verlet

Design decision source: [design-references.md §8](https://github.com/ColtonKawamura/SoftPack/blob/main/docs/design-references.md#8-damping).
Status: pre-release (`0.1.0-DEV`); the engine in `src/` implements the settings on this page.

## Summary

- `integrator = :centered_velocity_verlet` is the default integrator of `DampedDynamics`.
- It is velocity Verlet with the dashpot evaluated on the end-of-step velocity $\mathbf v_{n+1}$, so the velocity update is implicit.
- It costs a linear solve over the contacts every step, and in return its stable step does not shrink as damping grows.
- Its restart needs only positions, velocities and the contact history.
- The other two integrators are [lagged velocity Verlet](Lagged-velocity-Verlet) and [semi-implicit Euler](Semi-implicit-Euler-for-DampedDynamics).

## Setting

---

### `DampedDynamics(integrator = :centered_velocity_verlet)`

```julia
pack(                                             # run the packing
    algorithm = DampedDynamics(                   # damped dynamics instead of the default FIRE
        integrator = :centered_velocity_verlet,   # dashpot on the end-of-step velocity (default)
    )                                             # end of DampedDynamics call
)                                                 # end of pack call
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and relaxed until a force-balanced configuration is found.
- `algorithm = DampedDynamics(...)` — [damped dynamics](Algorithms-and-combinations), Newton's equations with contact dashpots.
- `integrator = :centered_velocity_verlet` **(default)** — the dashpot force uses the end-of-step velocity $\mathbf v_{n+1}$.
  - **SoftPack choice**: of the three integrators it is the most accurate, and its stable step does not shrink with damping ([reasons](Algorithms-and-combinations#the-integrator-centered-velocity-verlet)).

---

## Why the dashpot needs a choice

With a dashpot the new acceleration depends on a velocity $\mathbf v^{\ast}$:

$$
\mathbf a_{n+1} =
\frac{
\mathbf F(\mathbf r_{n+1}) -
\underbrace{
\gamma\,\mathbf v^{\ast}
}_\text{dashpot}
}{m}
$$

- Velocity Verlet computes $\mathbf v_{n+1}$ from $\mathbf a_{n+1}$, so $\mathbf v_{n+1}$ does not exist yet when $\mathbf a_{n+1}$ is needed.
- [Lagged velocity Verlet](Lagged-velocity-Verlet) puts $\mathbf v^{\ast} = \mathbf v_{n+1/2}$, which is explicit.
- [Semi-implicit Euler](Semi-implicit-Euler-for-DampedDynamics) puts $\mathbf v^{\ast} = \mathbf v_n$, which is also explicit.
- This page puts $\mathbf v^{\ast} = \mathbf v_{n+1}$ and solves for it.

## Steps

Steps 0, 1 and 2 are the same as in [lagged velocity Verlet](Lagged-velocity-Verlet), and the undamped version of the scheme is in [§12](Time-step#stability-without-damping).

0. Hold on to $\mathbf a_n$ from the previous step (same as [lagged velocity Verlet](Lagged-velocity-Verlet)).

1. Move the positions (same as [lagged velocity Verlet](Lagged-velocity-Verlet)):

$$
\mathbf r_{n+1} =
\mathbf r_n +
\mathbf v_n\,\Delta t +
\tfrac12\,\mathbf a_n\,\Delta t^2
$$

2. Predict the half-step velocity (same as [lagged velocity Verlet](Lagged-velocity-Verlet); the undamped scheme has no half-step velocity):

$$
\mathbf v_{n+1/2} =
\mathbf v_n + \,\mathbf a_n\,
\underbrace{
\frac{\Delta t}{2}
}_\text{half step}
$$

3. Finish the velocity with the second half kick. $\mathbf v_{n+1}$ is the unknown here, and it appears on both sides through the dashpot (differs from the other two):

$$
\mathbf v_{n+1} =
\mathbf v_{n+1/2} +
\underbrace{
\frac{\Delta t}{2}
}_\text{half step}
\,
\underbrace{
\mathbf a_{n+1}
}_\text{new acceleration}
$$

- The kick is the same as the last step of the undamped scheme, because $\mathbf v_{n+1/2} = \mathbf v_n + \tfrac12\,\mathbf a_n\,\Delta t$.
- Put $\mathbf a_{n+1}$ in with the dashpot on the end velocity, so the unknown shows up on the right:

$$
\mathbf v_{n+1} =
\mathbf v_{n+1/2} +
\underbrace{
\frac{\Delta t}{2}
}_\text{half step}
\,
\frac{
\mathbf F(\mathbf r_{n+1}) -
\underbrace{
\gamma\,\mathbf v_{n+1}
}_\text{dashpot on end velocity}
}{m}
$$

- Move the dashpot term to the left and factor out $\mathbf v_{n+1}$:

$$
\underbrace{
\left(1 + \frac{\gamma\,\Delta t}{2m}\right)
}_\text{damping factor}
\mathbf v_{n+1} =
\mathbf v_{n+1/2} +
\underbrace{
\frac{\Delta t}{2m}\,\mathbf F(\mathbf r_{n+1})
}_\text{force kick}
$$

- **One particle:** divide by the damping factor, which is larger than 1, so damping shrinks the new velocity.

$$
\mathbf v_{n+1} =
\frac{
\mathbf v_{n+1/2} + \text{force kick}
}{
\text{damping factor}
}
$$

- **Many particles:** multiply the factored equation by $m$ first, so the mass is explicit.

$$
\underbrace{
\left(m + \tfrac{\Delta t}{2}\,\gamma\right)
}_\text{one number}
\mathbf v_{n+1} =
m\,\mathbf v_{n+1/2} +
\tfrac{\Delta t}{2}\,\mathbf F(\mathbf r_{n+1})
$$

- Then swap each symbol for its many-particle version.
  - $m \to \mathbf M$, the masses on the diagonal.
  - $\gamma \to \boldsymbol\Gamma$, the damping matrix, which has entries linking particles in contact because a contact's dashpot depends on both particles' velocities.
  - $\mathbf v$ and $\mathbf F$ now hold every particle's values in one list.

$$
\underbrace{
\left(\mathbf M + \tfrac{\Delta t}{2}\,\boldsymbol\Gamma\right)
}_\text{matrix}
\mathbf v_{n+1} =
\mathbf M\,\mathbf v_{n+1/2} +
\tfrac{\Delta t}{2}\,\mathbf F(\mathbf r_{n+1})
$$

- The damping factor became a matrix, and a matrix cannot be divided into both sides, so $\mathbf v_{n+1}$ comes from a linear solve every step.
- The matrix is sparse, with entries only for particles that touch.

4. New acceleration, held for step 0 of the next step (new step; the other two integrators get $\mathbf a_{n+1}$ in step 2):

$$
\mathbf a_{n+1} =
\frac{
\mathbf F(\mathbf r_{n+1}) -
\underbrace{
\gamma\,\mathbf v_{n+1}
}_\text{end velocity}
}{m}
$$

## Properties

- **Stable step**: one damped oscillator of angular frequency $\omega$ is stable for every damping ratio $\zeta$ up to

$$
\omega\,\Delta t
 \le
\underbrace{
2
}_\text{no damping penalty}
$$

- A packing is stable up to $\Delta t \le 2/\omega_\text{max}$, with $\omega_\text{max}$ its highest mode frequency ([§12](Time-step#stability-with-damping), [§8](Damping#10-time-step-with-damping)).
  - For `ContactDamping` with its defaults the damping is stiffness-proportional, so the modes decouple and each obeys the one-oscillator bound ([Algorithms and combinations](Algorithms-and-combinations#worked-numbers)). **SoftPack note.**
  - In a test on 24-degree-of-freedom networks the limit stayed at $2/\omega_\text{max}$ for four random non-proportional damping matrices too, which is a test and not a proof.
- **Accuracy**: second order in the one-oscillator test at $\zeta = 0.01$, $0.05$, $0.3$ and $0.98$ ([Worked numbers](Algorithms-and-combinations#worked-numbers)).
- **Cost**: one linear solve over the contacts per step, plus one force evaluation.
- **Restart**: $\mathbf a_n$ is a function of $(\mathbf r_n, \mathbf v_n)$ and the contact history, so a restart stores only those ([§6](A-packing-that-does-not-converge#the-half-step-velocity)).

> [!WARNING]
> **Failure mechanisms of the centered velocity Verlet**
>
> - **Blow-up above the stable step**: when $\omega_\text{max}\,\Delta t$ exceeds 2 the highest mode flips sign and grows every step, and the run diverges.
> - **Cost**: the solve every step can make a run slower than an explicit integrator even though the step may be longer, as [Samiei2013] found for implicit integration in DEM.
> - **Nonlinear contacts**: the bound is for linear damping, and Hertzian and Mindlin contacts, clipped dashpots and the Coulomb limit change the matrices from step to step, so for them it is an estimate.
> - **Exact restart**: the restart test passed only for the lagged form so far, and the sliding flags are part of the stored contact history ([§7](Algorithms-and-combinations#the-tangential-spring-and-the-coulomb-limit), [§6](A-packing-that-does-not-converge#open-questions)).
>
> **How SoftPack mitigates this**
>
> - The run-time check of [§12](Time-step) compares $\Delta t$ with the stable step of the chosen integrator and warns when it is exceeded; it does not change the step.
> - The default step keeps a margin of about 13 or more over the stable step in the 3D worst case ([§12](Time-step#stability-with-damping)).
> - The restart file records the integrator and refuses a restart with a different one ([§6](A-packing-that-does-not-converge)).
> - The trade-offs: [lagged velocity Verlet](Lagged-velocity-Verlet) is explicit and needs no solve but its stable step shrinks as damping grows, and [semi-implicit Euler](Semi-implicit-Euler-for-DampedDynamics) is the cheapest but first order.

## Compared with the other two

| | Centered (default) | [Lagged](Lagged-velocity-Verlet) | [Semi-implicit Euler](Semi-implicit-Euler-for-DampedDynamics) |
|---|---|---|---|
| Dashpot uses | $\mathbf v_{n+1}$ (implicit) | $\mathbf v_{n+1/2}$ | $\mathbf v_n$ |
| Cost per step | a linear solve | one force evaluation | one force evaluation |
| Stable step, one oscillator | $\omega\,\Delta t \le 2$ | $\omega\,\Delta t \le 2\left(\sqrt{1+\zeta^2}-\zeta\right)$ | the same as lagged |
| Order, damped | 2 | 1 | 1 |
| Restart stores | $\mathbf r$, $\mathbf v$, contact history | also $\mathbf a_n$ | $\mathbf r$, $\mathbf v$, contact history |

## Open questions

- How the linear solve is done (the method, its tolerance, any preconditioner) is not designed.
- Whether the solve cost outweighs the longer step on packings is not measured; a benchmark is planned.
- Whether the $\omega\,\Delta t \le 2$ bound holds for Hertzian and Mindlin contacts and for clipped dashpots has not been tested on packings.
- How the run-time check estimates $\omega_\text{max}$ of a packing (the stiffest contact alone, or with the contact-number factor $\sqrt z$) is not designed.

## Related pages

- [§7 Algorithms and combinations](Algorithms-and-combinations): the `integrator` setting and its reasons.
- [§8 Damping](Damping): the dashpots, and the stability derivation with damping.
- [§12 Time step](Time-step): $t_\text{col}$, the default step and the run-time check.
- [§6 A packing that does not converge](A-packing-that-does-not-converge): the restart state.
- [Lagged velocity Verlet](Lagged-velocity-Verlet), [Semi-implicit Euler](Semi-implicit-Euler-for-DampedDynamics).

## References

- **[Samiei2013]** K. Samiei, B. Peters, M. Bolten, A. Frommer (2013). *Assessment of the potentials of implicit integration method in discrete element modelling of granular matter*. Computers & Chemical Engineering **49**, 183--193. [doi:10.1016/j.compchemeng.2012.10.009](https://doi.org/10.1016/j.compchemeng.2012.10.009).
