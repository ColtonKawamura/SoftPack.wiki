# Interface and naming

## Quick‑start guide for new SoftPack users

SoftPack centers around the `pack()` function. Below is a short walk‑through.

### 1. Create a packing with defaults

```julia
default_packing = pack()        # run the packing with every default setting
```

- `default_packing` — the `Packing` that `pack()` returns, held in memory.
- `pack()` — runs the packing with no arguments, so every setting takes its default.
  - [Every default at a glance](Every-default-at-a-glance) lists every default.
  - [§2 Default packing](Default-packing) explains what the defaults produce: 2D, 256 particles, target pressure $10^{-4}$.

### 2. Customize a run with keywords

```julia
my_packing = pack(               # run the packing with the settings below
    particles_number = 2000,     # number of particles (default 256)
    target = Pressure(1e-4)      # target contact pressure (this value is the default)
)                                # end of pack call
```

- `pack(...)` — runs the packing with the settings you pass, and any keyword you leave out keeps its default.
  - [Every default at a glance](Every-default-at-a-glance) lists the defaults.
- `particles_number = 2000` — number of particles $N$ in the box, which is periodic by default ([Periodic boundaries](Default-packing#periodic-boundaries)).
  - The default is 256 ([why 256](Default-packing#256-particles)).
  - The particle sizes come from the size distribution ([§3 Particle size distribution and length unit](Particle-size-distribution-and-length-unit)).
- `target = Pressure(1e-4)` — compress until the contact (virial) pressure reaches $10^{-4}$.
  - The units are $k$ in 2D and $k/d$ in 3D ([Target pressure](Default-packing#target-pressure)).
  - This value is the default, so this line does not change the run.

### 3. Re‑use a set of settings

```julia
parameters = PackParameters(     # bundle keyword settings into a reusable value
    particles_number = 2000,     # number of particles (default 256)
    target = Pressure(1e-4)      # target contact pressure (this value is the default)
)                                # end of PackParameters
packing = pack(parameters)       # run the packing with the bundled settings
```

- `parameters = PackParameters(...)` — bundles keyword arguments for repeated use.
  - Nothing runs until `pack(parameters)` is called.
- `particles_number`, `target` — the same keywords as in step 2.
- `pack(parameters)` — runs the packing with the bundled settings and returns a `Packing`.
  - Pass the same `parameters` again to repeat the run.
  - The seed defaults to 1, so a repeat gives the same packing ([§10 Reproducibility](Reproducibility)).
  - Set `seed` to draw a different packing.

### 4. Work with the returned `Packing` object

```julia
my_packing = pack()             # run with defaults; the result stays in memory
```

- `my_packing` — a `Packing` struct held in memory.
  - `pack()` does **not** write a file.
  - If the run does not converge, `pack()` warns and returns the packing with `converged = false` ([§6 A packing that does not converge](A-packing-that-does-not-converge)).
- Inspect it, or pass it to other SoftPack functions.
  - `write_packing` writes it to disk (next step).
  - `find_rattlers(packing, rattlers_criteria)` applies a rattler rule ([§9 Rattler rules](Rattler-rules)).
- Only snapshots, a movie and `restart_file` write anything during a run, and all three are off by default.
  - Snapshots and the movie are described in [Snapshots and movie](Outputs#snapshots-and-movie).
  - `restart_file` is described in [§6 A packing that does not converge](A-packing-that-does-not-converge).

### 5. Write a packing to disk

```julia
write_packing(                  # write one Packing to disk
    "my_packing.h5",            # output path; HDF5 is the default format
    my_packing;                 # Packing returned by pack(); ; starts the keyword arguments
    rattlers_file = true,       # also write a second file with every particle, rattlers flagged (default false)
    compression = :gzip,        # lossless gzip, level 4 (default nothing = uncompressed)
    overwrite = true            # replace the files if they exist (default false = error)
)                               # end of write_packing call
```

- `write_packing(...)` — writes one `Packing` to disk.
  - It is a separate call from `pack()` ([§11 Outputs](Outputs)).
- `"my_packing.h5"` — the output path.
  - HDF5 is the default format ([File format: HDF5](Outputs#file-format-hdf5)).
  - One file holds the packing, its contacts, every setting and the provenance record ([§10](Reproducibility)).
  - It also holds the full state that `restart_packing` needs to continue the run ([§6](A-packing-that-does-not-converge)).
  - Julia, Python and MATLAB read it without extra software.
  - JLD2 and MATLAB `.mat` are not offered, since JLD2 files are HDF5 files anyway.
- `my_packing` — the `Packing` to write.
  - The `;` ends the positional arguments and starts the keyword arguments (Julia syntax).
- `rattlers_file = true` — also writes a second file with every particle and a rattler flag (default `false`).
  - By default a rattler rule runs, so the main file holds only the remaining particles, with their original ids.
  - The second file has the same layout as the main file.
  - The original ids match a particle across the two files and the restart state.
  - The second file is named after the main file: `my_packing.h5` gives `my_packing_rattlers.h5`, in the same directory.
  - With `rattlers_criteria = nothing` there is one file with every particle and no rattler flag.
  - With `rattlers_criteria = nothing` and `rattlers_file = true`, `write_packing` warns that no rattler rule was run and writes both files.
  - For details, see [Rattlers file](Outputs#rattlers-file-rattlers_file), [A second file with every particle](Outputs#a-second-file-with-every-particle) and [§9 Rattler rules](Rattler-rules).
- `compression = :gzip` — compresses the datasets with lossless gzip at level 4 (default `nothing`, uncompressed).
  - Every HDF5 installation can read the result.
  - It gives up memory mapping ([why](Outputs#why-compressed-datasets-cannot-be-memory-mapped)).
- `overwrite = true` — replaces the files if they already exist (default `false`, which stops with an error).
  - Both paths are checked before anything is written.
  - Each file is written to a temporary file and then renamed, so a job killed during a write leaves an existing file intact.
  - For details, see [Overwrite](Outputs#overwrite-overwrite) and [Safe writes](Outputs#safe-writes).
  - Packing files are small by default, so compression pays off mainly for snapshots, dense matrices and very large packings.
  - For details, see [Compression](Outputs#compression-compression) and [gzip compression](Outputs#gzip-compression).

## Further details

The rest of this page retains the full technical description of SoftPack’s interface, naming conventions, type‑dispatch mechanics, and the complete list of setting types. Consult those sections when you need deeper control or are extending the package.

---

*(This rewrite was performed to provide a concise high‑level guide for new users.)*