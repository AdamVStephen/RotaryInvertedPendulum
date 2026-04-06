# Minimal Project.toml

Replace full Project.toml by :

```
[deps]
DelimitedFiles = "8bb1440f-4735-579b-a4ab-409b98df4dab"
LinearAlgebra = "37e2e46d-f89d-539d-b4ee-838fcccc9c8e"
SparseArrays = "2f01184e-e22b-5df5-ae63-d93ebab69eaf"
Statistics = "10745b16-79ce-11e8-11f9-7d13ad32a3b2"

[compat]
julia = "1.11"
```

Run clean-julia.sh

```
cp Project.toml Project.toml.full.bak
cp Manifest.toml Manifest.toml.full.bak
rm -f Manifest.toml 
```

Run

```
~/.juliaup/bin/julia --startup-file=no --project=. -e 'using Pkg; Pkg.resolve(); Pkg.instantiate(); Pkg.precompile()'
```

Adding Plots gives what appears to be a warning (exit code is 1)

```
Info Packages marked with ⌅ have new versions available but compatibility constraints restrict them from upgrading. To see why use `status --outdated -m`
```
