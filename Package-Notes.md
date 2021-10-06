# GLM
## @Formula
`@formula` is a `macro` that converts `DataFrame` headers into `Terms`. It needs the exact headers to work. If the headers are generated instead, the `macro` will not work. In this case, construct the `formula` directly with `Term` types. `Term` takes `Symbol` types, which can take `String`.

Example of a `formula` for time-series data that does not use the macro ([Ref](https://discourse.julialang.org/t/using-all-independent-variables-with-formula-in-a-multiple-linear-model/43691)):
```
    for (name, col) ∈ pairs(eachcol(df1[:,2:end]))
        df2 = select(df, 1, name)
        time = Symbol(names(df2)[1])
        model = lm(Term(name) ~ Term(time), df2)
    end
```