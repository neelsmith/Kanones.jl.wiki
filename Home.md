These are just brief technical reminders to myself on how parts of the system are implemented.  A real user's guide and API documentation are being developed in the `docs` directory for building with `Documenter.jl`. Documentation for releases are published at [https://neelsmith.github.io/Kanones.jl/stable/](https://neelsmith.github.io/Kanones.jl/stable/).

## Overview of building SFST parser

1. **FST source** is added. Generic fst symbols are copied in, and project-specific alphabet is composed from the dataset objects orthography.  Currently, FST symbols are copied from local files;  should also offer (and default to) reading over the internet from Kanones.jl repository.
2. **Rules and stems** go through a parallel pipeline.  `readstemrow` and `readrulerow` functions dispatch to methods specific to 
a `KanonesIO` type.  These create objects that are `<: Stem` and `<: Rule` respectively.  
3. `<: Stem` and `<: Rule` objects can be piped into the `fst` function to generate strings of SFST.  An application could look like: `read[stem|rule]row(KanonesIO, delimitedrow) |> fst`.   
4. The `stemsarray` and `rulesarray` functions take a dataset and iterate through all `cex` files in the dataset.  These functions have a list of directories they specifically look for in each dataset. The output of the `fst` functions are written to `lexicon.fst` and `inflection.fst` in building a SFST parser.
5. The build system assembling all the parts and compiling the binary is installed (top-level fst files + `makefile`).  For each new analytical type, we add an acceptor transducer to `acceptor.fst`.


## Overview of reading parsed output

Top-level parsing in `parse.jl`:

- Each line of parsed output is parsed into an `Analysis` object which encapsulates the result as a URN for the morphological form, and a URN for the lexeme.
- The `analysisforline` function uses a dictionary keyed by analysis type to look up a function that can parse a particular type of analysis.  (The dictionary is created by the function `functionfollowsform`.)




## Overview of generating forms

1. As in building the parser, **rules and stems** are read from files using  `readstemrow` and `readrulerow` functions  that dispatch to methods specific to a `KanonesIO` type.  These create objects that are `<: Stem` and `<: Rule` respectively. 
2. The `generate` function takes a lexeme identifier, a form identifer, and a Kanones dataset.  Since analyses also contain both a lexeme and form, `generate` can alternatively work from an analysis and a dataset.