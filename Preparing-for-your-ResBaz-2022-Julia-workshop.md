# Installation of workshop resources

- [Install a correct version of the Julia compiler](https://github.com/ablaom/HelloJulia.jl/dev/FIRST_STEPS.md).

It takes some time to download and compile all the code we will need for these workshops. To reduce delays during the workshop, please follow these instructions before hand. (This will force precompilation of some of the specific libraries we will be using.) You can safely ignore any warnings you see. 

- **In a new Julia session** type the following at the `julia>` prompt:

```julia
ENV["JULIA_PKG_PRECOMPILE_AUTO"]=0
using Pkg
Pkg.activate(temp=true)
Pkg.develop(url="https://github.com/ablaom/HelloJulia.jl/#dev")
Pkg.activate(joinpath(Pkg.devdir(), "HelloJulia"))
Pkg.instantiate()
ENV["JULIA_PKG_PRECOMPILE_AUTO"]=1

using HelloJulia, MLJ, CairoMakie, Pluto, BetaML, DataFrames

```

This takes about 12 minutes on a 2018 MacBook Pro. You're done when the `julia>` prompt returns.

- Quit Julia with `control-D` or by entering `exit()`.

# For the adventurous

If you have time before the workshops to explore, you can try launching some interactive "Pluto" notebooks by relaunching Julia and typing:

```julia
using Pkg; Pkg.activate(joinpath(Pkg.devdir(), "HelloJulia"))
using HelloJulia
pluto_now()
```

This should launch a window in your browser with "Pluto" at the top. It will take about 3 or 4 minutes to load the first notebook you select, but after that loading should be quicker. 

You can kill the process by returning to the Julia window where you entered the above commands and entering `control-C` 6 or more times. 