# SoftPack Wiki — Agent Instructions

This file tells AI agents how to read and edit the SoftPack wiki consistently.

## Clone and push

The wiki is a separate git repo. Clone it, make changes, and push directly to `master`
(wiki repos have no PR workflow):

```bash
TMPDIR=$(mktemp -d)
git clone "https://$(gh auth token)@github.com/ColtonKawamura/SoftPack.wiki.git" "$TMPDIR"
cd "$TMPDIR"
git config user.name "Colton Kawamura"
git config user.email "48538658+ColtonKawamura@users.noreply.github.com"

# edit files

git add <file>
git commit -m "Short imperative description"

# push with retry on conflict
for i in 1 2 3 4 5; do
    git pull --rebase origin master && git push && break
    sleep $((i * 5))
done
```

---

## Page format for settings

Every setting on every page follows this template exactly:

~~~
---

### `TypeName(keyword = …)`

```julia
pack(
    argument = TypeName(
        keyword = value,    # (default) if this is the default
    )
)
```

- `pack(...)` — [runs the packing](Interface-and-naming); particles are compressed and
  relaxed until a force-balanced configuration is found.
- `argument = TypeName(...)` — brief description.
- `keyword = value` **(default)** — one-line description of what this keyword controls,

$$\text{equation that governs it}$$

Explanation text. Citation: [Author20XX] "exact quote if available."

---
~~~

### Rules

1. **Every setting gets its own `pack()` block** — the block must be runnable as-is.
2. **Multi-line format always** — never `pack(algorithm = DampedDynamics(...))` on one line.
3. **Mark every default** — `# (default)` on the value line in code; `**(default)**` in the bullet.
4. **One bullet per keyword** in order: `pack(...)` first (linked to Interface-and-naming), parent type second (linked to its page), then the specific keyword(s).
5. **Equation after the keyword bullet** — `$$...$$` on its own line immediately after.
6. **Hyperlink repeated boilerplate** — `pack(...)` → `[runs the packing](Interface-and-naming)`, `DampedDynamics(...)` → `[damped dynamics](Algorithms-and-combinations)`, `FIRE(...)` → `[Fast Inertial Relaxation Engine](FIRE-settings)`.
7. **`---` before each heading and after the last bullet.**
8. **Defaults must be defended** — cite a paper, a derivation number, or write "**SoftPack choice**" with a one-sentence reason.
9. **Options (non-defaults)** — no `(default)` marker.
10. **Internal links** use the page filename without `.md`, e.g. `[§13](Friction-models)`.
11. **One sentence per bullet** — a bullet holds at most one sentence; put extra explanation in sub-bullets, each also one sentence. Example: `rattlers_file = true` gets one top bullet saying what it does, then one sub-bullet each for the original ids, the second file's open question, the `rattlers_criteria = nothing` case, and the links to the detailed pages.

---

## Math

- Display math: `$$...$$` on its own line, never inside a code block.
- Inline math: `$...$`.
- North American English (color, neighbor, analyze, behavior).

---

## Which pages need settings blocks

Apply the `pack()` block format to any page that documents a keyword or sub-type passed to `pack()`. Pure reference pages (Home, Notation, References, _Sidebar) do not need blocks.

---

## Defaults reference

| Keyword | Default | Reason |
|---|---|---|
| `algorithm` | `FIRE()` | Fast, well-defined stopping criterion [Guenole2020] |
| `law_contact` | `Hookean(stiffness = 1.0)` | Simple; stiffness sets the time unit [OHern2003] |
| `friction_model` | `nothing` | Frictionless packings are the standard reference state |
| `mass_rule` | `EqualMass(1.0)` | Removes mass heterogeneity from mode structure |
| `convergence_criteria` | `RelativeForce(tolerance_force = 1e-8)` | Force balance; insensitive to rattlers |
| `timestep` | `CollisionTime(fraction_collision_time = 1/50)` | 50 steps per collision time; stable across contact numbers |
| `seed` | `1` | Deterministic by default; change to explore configurations |
| `rattlers_criteria` | `ContactCount(use_cone_test = true)` | Mechanically meaningful; cone test removes borderline cases |
| `dimension` | `2` | 2D packings are cheaper and well-studied |
| `particles_number` | `256` | Large enough for bulk statistics, cheap enough for quick runs |
| `particles_size_distribution` | `Bidisperse(...)` | Suppresses crystallization [OHern2003] |
| `boundary` | `Periodic()` | No surface layer; the box is a square or cube scaled isotropically [Agnolin2007] |
| `initial_state` | `Dilute(fraction_packing = 0.25)` | Loose start in which no particles touch [Agnolin2007] |
| `protocol` | `IsotropicCompression(strain_step = 1e-2)` | Needs only the target and `tolerance_pressure`; **SoftPack choice** |

**Damping defaults** (for `DampedDynamics`):

| Keyword | Default | Reason |
|---|---|---|
| `ratio_damping_normal` | `0.98` | Near-critical; fast equilibration without overdamping [Agnolin2007] |
| `ratio_damping_tangential` | `0.98` | Same ratio keeps $\Gamma = bK_0$; every mode decays independently [Somfai2005] |
| `mass_tangential` | `:with_rotation` | Uses true sliding mass $M_t$; one physical $\zeta$ per direction |
| `allow_attraction` | `false` | Cohesionless particles; pulling dashpot is unphysical [Somfai2005] |
| `limit_coulomb` | `:elastic` | Finished packing forces purely elastic; limit exact at rest [Agnolin2007] |
| `drag_model` | `nothing` | No drift damping; no extra time scale; modes ring not creep |
