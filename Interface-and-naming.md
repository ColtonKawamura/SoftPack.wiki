# Interface and naming

## Quick‑start guide for new SoftPack users

SoftPack centers around the `pack()` function. Below is a short walk‑through.

### 1. Create a packing with defaults
```julia
default_packing = pack()
```
- Runs the packing algorithm using every default setting.  
- See **[Every default at a glance](Every-default-at-a-glance)** for a list of defaults.

### 2. Customize a run with keywords
```julia
my_packing = pack(
    particles_count = 2000,   # number of particles
    target = Pressure(1e-4)   # target pressure (unitless)
)
```
- Any keyword not supplied keeps its default value.

### 3. Re‑use a set of settings
```julia
params = PackParams(
    particles_count = 2000,
    target = Pressure(1e-4)
)
packing = pack(params)
```
- `PackParams` bundles keyword arguments for repeated use.

### 4. Work with the returned `Packing` object
`pack()` returns a `Packing` struct held in memory; it does **not** write a file automatically.
```julia
my_packing = pack()
```
You can inspect `my_packing` or pass it to other SoftPack functions.

### 5. Write a packing to disk
```julia
write_packing(
    "my_packing.jld2",
    my_packing;
    rattlers_file = "rattlers.txt",
    compression = true
)
```
- Stores the packing in a JLD2 file.  
- Optional arguments export rattler information and enable compression.

## Further details

The rest of this page retains the full technical description of SoftPack’s interface, naming conventions, type‑dispatch mechanics, and the complete list of setting types. Consult those sections when you need deeper control or are extending the package.

---

*(This rewrite was performed to provide a concise high‑level guide for new users.)*