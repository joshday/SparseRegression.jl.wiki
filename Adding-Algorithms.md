# Adding Algorithms

### New Algorithms

A new `Algorithm` has a constructor using only keyword arguments

```julia
immutable MyAlg <: Algorithm
    # settings here
end
MyAlg(;kw...) = ...
```

### Buffer types
New algorithms need a corresponding struct to hold buffers:
```julia
immutable MyAlgBuffer
   # storage here
end
makebuffer(o::SparseReg{MyAlg}, obs::Obs) = MyAlgBuffer()
```

The buffer types are "hidden" for most users.  They are useful for fitting an entire solution path where we don't want to re-generate storage for each regularization parameter in the path.

### Fit
New algorithms need a fitting method
```julia
function fit!(o::SparseReg{MyAlgorithm}, obs::Obs, buffer = makebuffer(o, obs))
```