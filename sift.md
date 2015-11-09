https://sift-tool.org/

```sh
λ ~/head/julia $ sift -x jl Hello base/
base/docs/basedocs.jl:keywords[:hello] = keywords[:hi] = doc"Hello, Human."
base/docs/basedocs.jl:          return :( println("Hello, ", $name) )
base/docs/basedocs.jl:          println("Hello, "); println("World!")
base/docs/basedocs.jl:      foo() = (println("Hello, World!"); true)
base/docs/basedocs.jl:          println("Hello, ")
base/docs/helpdb.jl:julia> "Hello " * "world"
base/docs/helpdb.jl:"Hello world"
```

```sh
λ ~/head/julia $ grep -R --include "*.jl" Hello base
base/docs/basedocs.jl:keywords[:hello] = keywords[:hi] = doc"Hello, Human."
base/docs/basedocs.jl:          return :( println("Hello, ", $name) )
base/docs/basedocs.jl:          println("Hello, "); println("World!")
base/docs/basedocs.jl:      foo() = (println("Hello, World!"); true)
base/docs/basedocs.jl:          println("Hello, ")
base/docs/helpdb.jl:julia> "Hello " * "world"
base/docs/helpdb.jl:"Hello world"
```