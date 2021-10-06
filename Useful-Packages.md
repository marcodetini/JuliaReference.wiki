### General Development

[Revise](https://github.com/timholy/Revise.jl) - Modify code and use the changes without restarting Julia.

### Data Wrangling

- [Tables](https://github.com/JuliaData/Tables.jl) [[Docs](https://tables.juliadata.org/stable/)] - Interface for tabular data.
- [DataFrames](https://github.com/JuliaData/DataFrames.jl) [[Docs](https://dataframes.juliadata.org/stable/)]  - Structure for storing tabular data, like in pandas. Uses Tables interface.
- [CSV](https://github.com/JuliaData/CSV.jl) [[Docs](https://csv.juliadata.org/stable/)] - Load CSV files into Table that can be passed to a DataFrame or other structure.

### Stats

- [GLM](https://github.com/JuliaStats/GLM.jl) [[Docs](https://juliastats.org/GLM.jl/stable/)] - Generalize linear statistical models.
  - `@formula` is a `macro` that converts `DataFrame` headers into `Terms`. It needs the exact headers to work. If the headers are generated instead, the `macro` will not work. In this case, construct the `formula` directly with `Term` types. `Term` takes `Symbol` types, which can take `String`.
  - Example of a `formula` for time-series data that does not use the macro ([Ref](https://discourse.julialang.org/t/using-all-independent-variables-with-formula-in-a-multiple-linear-model/43691)):
  - ```
    for (name, col) ∈ pairs(eachcol(df1[:,2:end]))
        df2 = select(df, 1, name)
        time = Symbol(names(df2)[1])
        model = lm(Term(name) ~ Term(time), df2)
    end
    ```

### Web App Creation

### Package Creation

[PkgTemplates](https://github.com/invenia/PkgTemplates.jl/) - Create reproducible templates for new packages.