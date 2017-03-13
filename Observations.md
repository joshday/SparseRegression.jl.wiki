# Observations

`Obs` is a simple type designed to hold the observations and weights of a model.  

```julia
immutable Obs{W <: AVec, X <: AMat, Y <: AVec}
    x::X
    y::Y
    w::W
end
Obs(x::AMat, y::AVec, w::AVec = Ones(y)) = Obs(x, y, w)
```

The default weight vector for `Obs` is called `Ones`
```julia
#-------------# constant vector of ones
immutable Ones <: AbstractVector{Float64} 
    n::Int 
end
Ones(y::AVec) = Ones(length(y))
Base.size(o::Ones) = (o.n, )
Base.getindex(o::Ones, i::Integer) = 1.0
```

This allows you to write algorithms that work for both weighted and unweighted observations rather easily