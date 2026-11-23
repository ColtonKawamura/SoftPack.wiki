# Interface and naming

## Quick‑start guide for new SoftPack users

SoftPack centers around the `pack()` function. Below is a short walk‑through.

### 1. Create a packing with defaults

```julia
default_packing = pack()        # run the packing with every default setting
```

- `default_packing` — the `Packing` that `pack()` returns, held in memory.
- `pack()` — runs the packing with no arguments, so every setting takes its default. [Every default at a glance](Every-default-at-a-glance) lists them; [§2 Default packing](Default-packing) explains what they produce (2D, 256 particles, target pressure $10^{-4}$).

### 2. Customize a run with keywords

```julia
my_packing = pack(              # run the packing with the settings below
    particles_count = 2000,     # number of particles (default 256)
    target = Pressure(1e-4)     # target contact pressure (this value is the default)
)                               # end of pack call
```

- `pack(...)` — keywords override defaults; any keyword you leave out keeps its default ([Every default at a glance](Every-default-at-a-glance)).
- `particles_count = 2000` — number of particles $N$ in the periodic box. The default is 256 ([why 256](Default-packing#256-particles)). The particle sizes come from the size distribution ([§3 Particle size distribution and length unit](Particle-size-distribution-and-length-unit)).
- `target = Pressure(1e-4)` — compress until the contact (virial) pressure reaches $10^{-4}$, in units of $k$ (2D) or $k/d$ (3D). That value is the default, so this line does not change the run ([Target pressure](Default-packing#target-pressure)).

### 3. Re‑use a set of settings

```julia
params = PackParams(            # bundle keyword settings into a reusable value
    particles_count = 2000,     # number of particles (default 256)
    target = Pressure(1e-4)     # target contact pressure (this value is the default)
)                               # end of PackParams
packing = pack(params)          # run the packing with the bundled settings
```

- `params = PackParams(...)` — only bundles keyword arguments for repeated use; nothing runs yet.
- `particles_count`, `target` — the same keywords as in step 2.
- `pack(params)` — runs the packing with the bundled settings and returns a `Packing`. Pass the same `params` again to repeat the run. The random seed defaults to 1, so a repeat gives the same packing; set `seed` to draw a different one ([§10 Reproducibility](Reproducibility)).

### 4. Work with the returned `Packing` object

```julia
my_packing = pack()             # run with defaults; the result stays in memory
```

- `my_packing` — a `Packing` struct held in memory. `pack()` does **not** write a file. If the run does not converge, `pack()` warns and returns the packing with `converged = false` ([§6 A packing that does not converge](A-packing-that-does-not-converge)).
- Inspect it, or pass it to other SoftPack functions: `write_packing` (next step), or `find_rattlers(packing, rule)` to apply a rattler rule ([§9 Rattler rules](Rattler-rules)).
- The only things written during a run are the optional snapshots and movie ([Snapshots and movie](Outputs#snapshots-and-movie)) and the optional `restart_file` ([§6](A-packing-that-does-not-converge)). All three are off by default.

### 5. Write a packing to disk

```julia
write_packing(                  # write one Packing to disk
    "my_packing.h5",            # output path; HDF5 is the default format
    my_packing;                 # Packing returned by pack(); ; starts the keyword arguments
    rattlers_file = true,       # also write a second file with every particle, rattlers flagged (default false)
    compression = :gzip         # lossless gzip, level 4 (default nothing = uncompressed)
)                               # end of write_packing call
```

- `write_packing(...)` — writes one `Packing` to disk. It is a separate call from `pack()` ([§11 Outputs](Outputs)).
- `"my_packing.h5"` — the output path. The default format is HDF5: one binary file holds the packing, its contacts, every setting, the provenance record ([§10](Reproducibility)) and the full state that `restart_packing` needs to continue the run ([§6](A-packing-that-does-not-converge)). Julia, Python and MATLAB read it without extra software ([File format: HDF5](Outputs#file-format-hdf5)). JLD2 and MATLAB `.mat` are not offered; JLD2 files are HDF5 files anyway.
- `my_packing` — the `Packing` to write. The `;` ends the positional arguments and starts the keyword arguments (Julia syntax).
- `rattlers_file = true` — default `false`. By default a rattler rule runs, so the main file holds only the remaining particles, with their original ids. `true` also writes a second file with every particle and a rattler flag, in the same layout; the original ids match a particle across the two files and the restart state. **Where the second file goes is not designed yet:** its name and path are an open question ([Open questions](Outputs#open-questions)). With `rattlers = nothing` there is one file with every particle. See [Rattlers file](Outputs#rattlers-file-rattlers_file), [A second file with every particle](Outputs#a-second-file-with-every-particle) and [§9 Rattler rules](Rattler-rules).
- `compression = :gzip` — default `nothing`, which leaves the datasets uncompressed. `:gzip` is lossless, level 4, and readable by every HDF5 installation. It gives up memory mapping ([why](Outputs#why-compressed-datasets-cannot-be-memory-mapped)). Packing files are small by default; compression pays off for snapshots, dense matrices and very large packings. See [Compression](Outputs#compression-compression) and [gzip compression](Outputs#gzip-compression).

## Further details

The rest of this page retains the full technical description of SoftPack’s interface, naming conventions, type‑dispatch mechanics, and the complete list of setting types. Consult those sections when you need deeper control or are extending the package.

---

*(This rewrite was performed to provide a concise high‑level guide for new users.)*