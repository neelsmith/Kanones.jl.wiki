
## Overview of building SFST parser

1. ✅ FST source is copied over (generic fst symbols, and project-specific alphabet).  Currently, from local files;  should also offer (and default to) reading over the internet from Kanones.jl repository.
2. Rules and stems go through a parallel pipeline:
    - `read[stem|rule]row(KanonesIO, delimitedrow) |> fst`
3. Build system installed (top-level fst + make file)


##