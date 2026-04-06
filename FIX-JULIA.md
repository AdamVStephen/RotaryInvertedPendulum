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

Adding the optimimization pulls in a few hundred packages including SciML base and we end up with one warning.

```
   3439.2 ms  ✓ Symbolics → SymbolicsPreallocationToolsExt
 158254.7 ms  ✓ ModelingToolkitBase
  14755.5 ms  ✓ ModelingToolkitBase → MTKLatexifyExt
  16208.3 ms  ✓ OptimizationMOI
  16768.9 ms  ✓ ModelingToolkitBase → MTKChainRulesCoreExt
  82 dependencies successfully precompiled in 348 seconds. 419 already precompiled.
  1 dependency had output during precompilation:
┌ OptimizationMOI
│  WARNING: could not import ModelingToolkitBase.mergedefaults into OptimizationMOI
└  
```

After adding packages E the result is

```
  11529.8 ms  ✓ OrdinaryDiffEq
   7698.8 ms  ✓ DelayDiffEq → DelayDiffEqStochasticDiffEqCoreExt
 189731.1 ms  ✓ BoundaryValueDiffEqFIRK
  21754.5 ms  ✓ BoundaryValueDiffEq
  25949.4 ms  ✓ DifferentialEquations
  73 dependencies successfully precompiled in 279 seconds. 542 already precompiled.
  1 dependency had output during precompilation:
┌ StochasticDiffEqCore
│  WARNING: using DiffEqNoiseProcess.save_noise! in module StochasticDiffEqCore conflicts with an existing identifier.
```
└  

After erbuilding the environment successively (and possibly in a different order...) it is possible to 
resolve all packages and to start the application, but we get the following runtime error.


```
ERROR: LoadError: UndefVarError: `simplify` not defined in `RotaryInvertedPendulum`
Hint: It looks like two or more modules export different bindings with this name, resulting in ambiguity. Try explicitly importing it from a particular module, or qualifying the name with the module it should come from.
Hint: a global variable of this name may be made accessible by importing SymbolicUtils in the current active module Main
Hint: a global variable of this name may be made accessible by importing Symbolics in the current active module Main
Hint: a global variable of this name may be made accessible by importing JuMP in the current active module Main
Stacktrace:
 [1] generate_dynamics(dyn_params::Tuple{Vector{Float16}, Float16, Matrix{Float64}, Float64, Float64}, x_equil::Vector{Float64})
   @ RotaryInvertedPendulum ~/github.com/AdamVStephen/RotaryInvertedPendulum.A/src/modelling_funcs.jl:131
 [2] top-level scope
   @ ~/github.com/AdamVStephen/RotaryInvertedPendulum.A/src/main.jl:9
in expression starting at /home/astephen/github.com/AdamVStephen/RotaryInvertedPendulum.A/src/main.jl:9
```

