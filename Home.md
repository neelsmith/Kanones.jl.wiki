Work notes.

1. ✅ FST source is copied over (generic fst symbols, and project-specific alphabet)
2. Rules and stems go through a parallel pipeline:
    - `read[stem|rule]row(KanonesIO, delimitedrow) |> fst`
3. Build system installed (top-level fst + make file)