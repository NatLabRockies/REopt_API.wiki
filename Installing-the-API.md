

## Julia and dependencies
[instructions for installing Julia packages](https://julialang.github.io/Pkg.jl/v1/environments/#Using-someone-else's-project-1)
then:(?)
```
(v1.2) pkg> build PyCall
```

### Connecting PyCall
Within your activated reopt_api python environment:
```
python
>>> import julia
>>> julia.install()
```
or does this have to be run in reopt.jl?